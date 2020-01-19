## 19/01/2020
### Docker basics

**Tutorial:** [Docker images for ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-3.1)

Key points:
* Use `docker build` to build docker image
* Use `docker run` to run the image
* bin/object folders must be cleared from the solution because obj\project.assests.json may contain libraries based on local folder directories

**Tutorial:** [ Containerize a .NET Core app](https://docs.microsoft.com/en-us/dotnet/core/docker/build-container)

Key points:
* Followed the tutorial to containerize the image I built from previous step
* Use ` docker logs <container_id> ` to check logs
* Changed ``

Resources:
>[ASP.NET Core Runtime docker image description](https://hub.docker.com/_/microsoft-dotnet-core-aspnet/)

## 18/01/2020
### Docker basics:

* Use `docker login` to connect to Google Container Registry (under Linux mode):
```
docker login -u _json_key --password-stdin https://gcr.io < keyfile.json
```
keyfile.json being google service account key (.json format)

* Use `docker pull` to get image from Google Container Registry 

* Use `docker save` to save images to local file:
```
docker save <Image:Tag> > C:\1.tar
```
* Use `docker rm` to remove an image. To remove all images, use:
```
@echo off
FOR /f "tokens=*" %%i IN ('docker ps -aq') DO docker rm %%i
FOR /f "tokens=*" %%i IN ('docker images --format "{{.ID}}"') DO docker rmi %%i
```

## 17/01/2020
### Google Could & Github Action basics:
1. Generate a key from GKE service account, get a json key file
2. Encode the whole json string to base64
3. Setup GKE_KEY to the encoded code in GitHub Secret

## 16/01/2020
### Project kick start
1. Created initial solution
2. Pushed to GitHub
3. Created database instance using MongoDB Atlas (Database server)
4. Scope to use Docker for CI
5. Scope to use GitHub Actions for pipeline
6. Scope to use Google Cloud to hold docker and containerize the application

