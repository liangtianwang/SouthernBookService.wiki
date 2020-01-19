## 19/01/2020
1. Build docker image locally using docker build

## 18/01/2020

1. Installed docker desktop windows for local testing
2. Docker login to pull image from Google Container Registry (under Linux mode) using google service account key (.json file)
```
docker login -u _json_key --password-stdin https://gcr.io < keyfile.json
```
3. Pull Google Container Registry image pull command
```
docker pull gcr.io\xxxxxxxxxxxxxxxxxxxxxxx
```
4. Get image file out:
```
docker save <Image:Tag> > C:\1.tar
```

## 17/01/2020

About Google Could setup for Github pipeline:

1. Generate a key from GKE service account, get a json key file
2. Encode the whole json string to base64
3. Setup GKE_KEY to the encoded code in GitHub Secret

## 16/01/2020

1. Created initial solution
2. Pushed to GitHub
3. Created database instance using MongoDB Atlas (Database server)
4. Scope to use Docker for CI
5. Scope to use GitHub Actions for pipeline
6. Scope to use Google Cloud to hold docker and containerize the application

