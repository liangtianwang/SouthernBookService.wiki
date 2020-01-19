## 19/01/2020

**Docker basis**

**Tutorial:** [Docker images for ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-3.1)

Note:
* Followed the tutorial to build an image from Docker windows on my local machine
* bin/object folders must be cleared from the solution because obj\project.assests.json may contain libraries based on local folder directories

**Tutorial:** [ Containerize a .NET Core app](https://docs.microsoft.com/en-us/dotnet/core/docker/build-container)

Note:
* Followed the tutorial to containerize the image I built from previous step
* Use ` docker logs <container_id> ` to check logs

## 18/01/2020

**Docker basis:**
* Docker login to pull image from Google Container Registry (under Linux mode) using google service account key (.json file)
```
docker login -u _json_key --password-stdin https://gcr.io < keyfile.json
```
* Pull Google Container Registry image pull command
```
docker pull gcr.io\xxxxxxxxxxxxxxxxxxxxxxx
```
* Get image file out: 
```
docker save <Image:Tag> > C:\1.tar
```

## 17/01/2020

**Google Could setup / Github action basis:**

1. Generate a key from GKE service account, get a json key file
2. Encode the whole json string to base64
3. Setup GKE_KEY to the encoded code in GitHub Secret

## 16/01/2020
**Project kick start**
1. Created initial solution
2. Pushed to GitHub
3. Created database instance using MongoDB Atlas (Database server)
4. Scope to use Docker for CI
5. Scope to use GitHub Actions for pipeline
6. Scope to use Google Cloud to hold docker and containerize the application

