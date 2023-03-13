You can rename the Docker image and container. To do this, stop and delete the running container called portainer-ce and the corresponding image:

``docker stop portainer-ce
docker rm portainer-ce
docker image rm portainer/portainer-ce``

Then load the latest portainer-ce image, rename it and delete the image named portainer-ce, e.g.:

``docker pull portainer/portainer-ce
docker image tag portainer/portainer-ce:latest example/hafen-ce:latest
docker image rm portainer/portainer-ce``

The previous Portainer-ce volume remains and is allocated as before when the new container is started:

``docker run -d -p 8000:8000 -p 9000:9000 --name hafen-ce --restart always -v /var/run/docker.sock:/var/run/docker.sock -v portainer-ce:/data example/hafen-ce:latest``

Of course, you can also create a new volume and move the contents of the old volume to the new one. Once started, Portainer can be reached as before. After restarting the HA host, the error no longer appears in the Supervisor log.