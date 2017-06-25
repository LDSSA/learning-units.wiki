## build and tag new Dockerfile image

```
docker build -t ldssa .
docker tag ldssa ldssa/learning-units
``

## login to docker to be able to push

`docker login --email <email> --password <password>`

## push new image

`docker push ldssa/learning-units`