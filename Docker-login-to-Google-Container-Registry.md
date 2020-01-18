Install Docker Windows
Switch to Linux mode

Get Google Cloud service account json key

```
docker login -u _json_key --password-stdin https://gcr.io < keyfile.json
```

get Google Container Registry image pull command

```
docker pull gcr.io\xxxxxxxxxxxxxxxxxxxxxxx
```

Get image file out:

```
docker save <Image:Tag> > C:\1.tar
```