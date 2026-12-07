# Creating CI/CD pipelines for GKE clusters

Four checkpoints, one per task. Tasks 1 to 3 are Cloud Shell blocks, Task 4 is Console clicks.

## Known lab traps/bugs (read first)

1. The zone and region are different in every lab instance. Setup reads them from dev-cluster, nothing is typed by hand. A pipeline in the wrong region = checks score 0.
2. cloudbuild.yaml must contain two Cloud Build variables (SHORT_SHA and REVISION_ID) written exactly. The lab's version depends on backslashes surviving the paste. Here the files are written with plain tokens and filled in by the next block, with a check that no token is left.
3. Run by hand, `gcloud builds submit` has no commit ID, so the release is always named rel-a, and a second successful run fails with "release already exists". Task 2 Block 5 handles this: it skips the build when rel-a is already there.
4. Same for the trigger in Task 3: do not run it twice on the same commit, the release name would repeat.
5. The clone is already a Git repo and its branch may not be called master. The push line here sends whatever branch you are on to master, which is what the trigger watches.
6. Task 4: the promotion to prod stops and waits for approval. That is expected, you approve it yourself.
7. Each build takes 2-4 minutes and each rollout another 1-3. Wait for the dev box in Cloud Deploy to go green before clicking a check.
8. The checker lags. If a check fails, wait 30-60 seconds and click again.
9. Trust the countdown on your lab page, not the advertised duration.
10. The first build can fail at step 2 (the release step) with PERMISSION_DENIED and USER_PROJECT_DENIED for the account ending in -compute@developer.gserviceaccount.com. Seen in a real run: that account already had the Editor role, and the same build passed a few minutes later with no IAM change. Wait and run it again. A build that fails there has not created a release, so the re-run is safe. Block 5 retries for you.
11. Do not try to fix trap 10 by granting roles. The student account cannot change project IAM (setIamPolicy is denied).
12. Blank values. If the lab's own blocks are pasted into a shell that has lost its variables (a reconnected Cloud Shell starts empty), the files are written with holes: gcr.io//helloworld in cloudbuild.yaml and kubernetes-app.yaml, an empty region in cloudbuild.yaml, projects//locations// in clouddeploy.yaml. Seen in a real run in all three files. The blocks here read the values from files in your home folder, so they do not have this problem, and Task 2 Block 4 checks for it.
13. The checks for Task 2 and Task 3 pass even when the rollout to dev has failed. With a blank image name the builds succeed, the pods sit in InvalidImageName, every release shows "Failed deployment to dev", and you only find out at Task 4, where there is nothing healthy to promote. Do the health check before Task 4.
14. Always push to the remote named to-google. The clone also has a remote named origin that points at GitHub. A push there asks for a GitHub username: press Ctrl+C, nothing was sent.

## Setup

Paste as is. Everything is detected.

```bash
gcloud config get-value project > ~/project
gcloud projects describe `cat ~/project` --format="value(projectNumber)" > ~/projnum
gcloud container clusters list --filter="name=dev-cluster" --format="value(location)" > ~/loc
cat ~/loc | sed 's|^\(.*[0-9]\)-[a-z]|\1|' > ~/region
gcloud container clusters list --format="table(name,location,status)"
head ~/project ~/projnum ~/loc ~/region
```

You should see dev-cluster, staging-cluster and prod-cluster RUNNING, then your project ID, project number, the cluster location and its region (the location without the final letter). None may be empty.

## Task 1. Build and push the app by hand

```bash
gcloud services enable container.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com clouddeploy.googleapis.com cloudresourcemanager.googleapis.com
gcloud auth configure-docker --quiet
git clone https://github.com/haggman/HelloWorldNodeJs.git ~/HelloWorldNodeJs
cd ~/HelloWorldNodeJs
docker build -t gcr.io/`cat ~/project`/helloworld .
docker push gcr.io/`cat ~/project`/helloworld
gcloud container images list --repository=gcr.io/`cat ~/project`
```

You should see the push finish with a digest line, and gcr.io/your-project/helloworld listed.

Check my progress: Create a basic Node.js application from the Google Cloud Console

## Task 2. Cloud Build and Cloud Deploy pipeline

Block 1 - cloudbuild.yaml and skaffold.yaml:

```bash
cd ~/HelloWorldNodeJs
cat <<'EOF' > cloudbuild.yaml
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/PROJECT_X/helloworld', '.']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/PROJECT_X/helloworld']
  - name: gcr.io/google.com/cloudsdktool/cloud-sdk
    entrypoint: gcloud
    args:
      [
        "beta", "deploy", "releases", "create", "rel-DOLLAR_X{SHORT_SHA}a",
        "--delivery-pipeline", "helloworld-pipeline",
        "--region", "REGION_X",
        "--annotations", "commitId=DOLLAR_X{REVISION_ID}",
        "--images", "helloworld=gcr.io/PROJECT_X/helloworld"
      ]
options:
  logging: CLOUD_LOGGING_ONLY
EOF
cat <<'EOF' > skaffold.yaml
apiVersion: skaffold/v2beta16
kind: Config
deploy:
  kubectl:
    manifests:
      - kubernetes-app.yaml
EOF
ls cloudbuild.yaml skaffold.yaml
```

Block 2 - clouddeploy.yaml (the pipeline and its three targets):

```bash
cd ~/HelloWorldNodeJs
cat <<'EOF' > clouddeploy.yaml
apiVersion: deploy.cloud.google.com/v1beta1
kind: DeliveryPipeline
metadata:
  name: helloworld-pipeline
description: helloworld application delivery pipeline
serialPipeline:
 stages:
 - targetId: dev
   profiles: []
 - targetId: staging
   profiles: []
 - targetId: prod
   profiles: []
---
apiVersion: deploy.cloud.google.com/v1beta1
kind: Target
metadata:
  name: dev
description: dev cluster
gke:
  cluster: projects/PROJECT_X/locations/LOC_X/clusters/dev-cluster
---
apiVersion: deploy.cloud.google.com/v1beta1
kind: Target
metadata:
  name: staging
description: staging cluster
gke:
  cluster: projects/PROJECT_X/locations/LOC_X/clusters/staging-cluster
---
apiVersion: deploy.cloud.google.com/v1beta1
kind: Target
metadata:
  name: prod
description: prod cluster
requireApproval: true
gke:
  cluster: projects/PROJECT_X/locations/LOC_X/clusters/prod-cluster
EOF
grep -c "kind:" clouddeploy.yaml
```

You should see 4.

Block 3 - kubernetes-app.yaml:

```bash
cd ~/HelloWorldNodeJs
cat <<'EOF' > kubernetes-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello-world-demo
  template:
    metadata:
      labels:
        app: hello-world-demo
    spec:
      containers:
      - name: hello-world-demo
        image: gcr.io/PROJECT_X/helloworld
        ports:
        - containerPort: 8080
        env:
          - name: PORT
            value: "8080"
---
apiVersion: v1
kind: Service
metadata:
  name: hello-world-demo
spec:
  type: LoadBalancer
  selector:
    app: hello-world-demo
  ports:
  - port: 80
    targetPort: 8080
EOF
grep -c "kind:" kubernetes-app.yaml
```

You should see 2.

Block 4 - fill in your project, location and region, and the two Cloud Build variables:

```bash
cd ~/HelloWorldNodeJs
sed -i "s|PROJECT_X|`cat ~/project`|g" cloudbuild.yaml clouddeploy.yaml kubernetes-app.yaml
sed -i "s|REGION_X|`cat ~/region`|g" cloudbuild.yaml
sed -i "s|LOC_X|`cat ~/loc`|g" clouddeploy.yaml
sed -i "s|DOLLAR_X|`printf '\044'`|g" cloudbuild.yaml
grep -c -E "PROJECT_X|REGION_X|LOC_X|DOLLAR_X" cloudbuild.yaml clouddeploy.yaml kubernetes-app.yaml
grep -c -E 'gcr.io//|projects//|locations//|"--region", ""' cloudbuild.yaml clouddeploy.yaml kubernetes-app.yaml
grep -n -E "SHORT_SHA|REVISION_ID|region|cluster:|image:" cloudbuild.yaml clouddeploy.yaml kubernetes-app.yaml
```

The first two checks must print 0 for all three files (the second one looks for the blank values of trap 12). The third shows SHORT_SHA and REVISION_ID each inside curly braces with the variable sign in front, your region, and your project and location in the cluster and image lines.

Block 5 - create the pipeline, run the build once, wait for the app on dev-cluster:

```bash
cd ~/HelloWorldNodeJs
gcloud beta deploy apply --file clouddeploy.yaml --region=`cat ~/region` --project=`cat ~/project`
if gcloud deploy releases describe rel-a --delivery-pipeline=helloworld-pipeline --region=`cat ~/region` > /dev/null 2>&1
then
  echo "release rel-a already exists, build skipped"
else
  for n in 1 2 3
  do
    gcloud builds submit --config cloudbuild.yaml && break
    echo "build failed, trying again in 90 seconds"
    sleep 90
  done
fi
gcloud container clusters get-credentials dev-cluster --location `cat ~/loc`
until kubectl get deploy hello-world-demo > /dev/null 2>&1 ; do sleep 15 ; done
kubectl rollout status deploy/hello-world-demo --timeout=300s
kubectl get svc hello-world-demo
```

You should see the build end with SUCCESS, then "successfully rolled out", and the service with an EXTERNAL-IP (if it says pending, run the last line again after a minute). Open that IP in a browser to see the app. In the Console, Cloud Deploy > helloworld-pipeline shows the dev box green.

The build is tried up to three times, 90 seconds apart, because of trap 10. A "build failed, trying again" line followed by SUCCESS is fine. Running the whole block again is also safe: it prints "release rel-a already exists, build skipped".

If all three tries fail, the block sits waiting for an app that will never arrive. Press Ctrl+C and read why the last build failed:

```bash
cd ~/HelloWorldNodeJs
gcloud builds list --limit=1 --format="value(id)" > ~/lastbuild
gcloud builds log `cat ~/lastbuild` | grep -E "ERROR|DENIED|reason" | head -10
grep -n -E "gcr.io|region" cloudbuild.yaml
```

- PERMISSION_DENIED or USER_PROJECT_DENIED at step 2: trap 10. Wait two more minutes and run Block 5 again.
- "invalid reference format" at step 0, or the last line shows gcr.io//helloworld or an empty region: trap 12. Run Blocks 1 to 4 again, then Block 5.

If the build says SUCCESS but the block ends with "error: timed out waiting for the condition", the pods are not starting. Run `kubectl get pods`. InvalidImageName means kubernetes-app.yaml has a blank image name (trap 12): run Blocks 1 to 4 again and carry on with Task 3, whose trigger run makes a new release from the corrected files. Block 5 will not rebuild, because rel-a already exists.

Check my progress: Configure your CI/CD pipeline with Cloud Build and Google Cloud Deploy

## Task 3. Trigger the pipeline from Git

Block 1 - commit, create the helloworld repo, push to its master branch:

```bash
cd ~/HelloWorldNodeJs
git init
git config --global user.email "you@example.com"
git config --global user.name "Student"
git config --global credential.'https://source.developers.google.com'.helper gcloud.sh
git add .
git commit -q -m "Initial commit"
gcloud source repos create helloworld
git remote add to-google https://source.developers.google.com/p/`cat ~/project`/r/helloworld
git push to-google HEAD:master
gcloud source repos list
```

You should see the push end with a "new branch" line for master, and helloworld in the repo list.

Block 2 - create the trigger HelloWorldJS, run it once, wait for the build:

```bash
gcloud builds triggers create cloud-source-repositories --name=HelloWorldJS --repo=helloworld --branch-pattern="^master`printf '\044'`" --build-config=cloudbuild.yaml --service-account=projects/`cat ~/project`/serviceAccounts/`cat ~/projnum`-compute@developer.gserviceaccount.com
gcloud builds triggers run HelloWorldJS --branch=master
sleep 30
until ! gcloud builds list --ongoing --format="value(id)" | grep -q . ; do sleep 15 ; done
gcloud builds list --limit=3 --format="table(id,status,createTime)"
```

You should see the newest build with status SUCCESS.

If the trigger create line fails, make it in the Console instead: Cloud Build > Triggers > Create trigger. Name HelloWorldJS. Source: repository helloworld (Cloud Source Repositories), branch: click the field and pick the master pattern from the list. Configuration: Cloud Build configuration file, location /cloudbuild.yaml. Service account: the one ending in -compute@developer.gserviceaccount.com. Create, then click Run on the trigger (branch master) and wait for the build in Cloud Build > History.

Block 3 - change the message, push, wait for the build and the new rollout:

```bash
cd ~/HelloWorldNodeJs
sed -i 's/World/World 2/' index.js
echo "// message updated" >> index.js
grep -n "World" index.js
git add .
git commit -q -m "Message updated"
git push to-google HEAD:master
sleep 30
until ! gcloud builds list --ongoing --format="value(id)" | grep -q . ; do sleep 15 ; done
gcloud builds list --limit=3 --format="table(id,status,createTime)"
sleep 90
kubectl rollout status deploy/hello-world-demo --timeout=300s
```

You should see "World 2" in index.js, a new build with status SUCCESS, and "successfully rolled out". Reload the app page: the new message shows. In Cloud Deploy the dev box shows the newest release.

Check my progress: Automate continuous integration using a Cloud Build trigger

## Before Task 4: check the app is really running

```bash
cd ~/HelloWorldNodeJs
kubectl get pods
grep -c -E 'gcr.io//|projects//|locations//|"--region", ""' cloudbuild.yaml clouddeploy.yaml kubernetes-app.yaml
gcloud deploy targets describe dev --region=`cat ~/region` | grep "cluster:"
gcloud deploy targets describe staging --region=`cat ~/region` | grep "cluster:"
gcloud deploy targets describe prod --region=`cat ~/region` | grep -E "cluster:|requireApproval"
```

You should see three pods Running with 1/1 ready, 0 for all three files, and each target with a full cluster path (your project, your location, the cluster name), plus requireApproval: true on prod. If so, go to Task 4.

If the pods show InvalidImageName, or a file count is not 0, this is trap 13. Run Task 2 Blocks 1 to 4 again (they rewrite the files and print the checks), then push the corrected files so the trigger makes a new release:

```bash
cd ~/HelloWorldNodeJs
git add .
git commit -q -m "Fix blank values"
git push to-google HEAD:master
sleep 30
until ! gcloud builds list --ongoing --format="value(id)" | grep -q . ; do sleep 15 ; done
gcloud builds list --limit=2 --format="table(id,status,createTime)"
kubectl rollout status deploy/hello-world-demo --timeout=600s
kubectl get pods
```

You should see a new build with status SUCCESS, "successfully rolled out", and three pods Running. The older releases stay red in Cloud Deploy, that is fine: promote the newest one.

If a target shows a blank cluster path, apply the corrected file again before promoting: `gcloud beta deploy apply --file clouddeploy.yaml --region=` followed by your region from `cat ~/region`.

## Task 4. Promote and approve (Console)

1. Console: Cloud Deploy > helloworld-pipeline. Click Refresh and wait until the dev box is green on the newest release. If it says "Failed deployment to dev", go back to the health check.
2. In the dev box click Promote (or the three-dot menu > Promote release), then Promote in the dialog. Wait for the staging box to go green.
3. In the staging box click Promote, then Promote again. This time it stops: prod needs approval.
4. Between staging and prod click Review, then Approve.
5. Wait for the prod box to go green.

Check my progress: Promote and approve releases
