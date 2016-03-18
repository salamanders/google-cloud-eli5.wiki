# My First Compute Engine Instance

Compute Engine > VM Instances > Create an Instance

    Name: instance-1
    Zone: us-central1-f // totally guessing that latest chip type is best chip
    Machine type: micro // because I'm cheap AND want to see if it fits!
    Boot disk: Debian GNU/Linux 8.3 (jessie) // the latest Debian.  Not sure why no Alpine or more minimal types, but sure, let's go with this.
    Service Account: ???
    Firewall: ???
    Advanced > Availability policy > Preemptibility = Off // but more on this later

Then install some interesting software, I'm going with the phantomjs headless browser.  SSH into your instance (from the cloud console or the command line) and run everything from [install.sh](/benmhill/google-cloud-eli5/blob/master/vm/install.sh)

And open up the instance to HTTP traffic.

```bash
gcloud compute firewall-rules create dev-http --allow tcp:8080,udp:8080 --description="Connect to phantomjs internal server"
```

Then copy over the [phantom_server.js](/benmhill/google-cloud-eli5/blob/master/vm/phantom_server.js) file to your instance.  I used SSH and cat, but this is where a Dockerfile would really shine.  Run the server and don't log out

```bash
phantomjs phantom_server.js 
```

All results in external IP that we can start throwing URLs at

    http:://(The ephemeral IP address listed along with your instance-1 in the cloud console):8080?url=http://espn.com

... which is a solid start. _However, 2005 called, it wants its web hosting back._

# Containers

Everything we did on the server to update the OS, install packages, and install/run our own binaries, is what Containers were born to do.  The dockerfile is the way of defining your container; you can think of it as the runtime environment _on_ the VM, where your app will be running. each MVM is a real VM you can ssh to, and on that VM is a docker instance running a sub-environment which is determined by your dockerfile. The dockerfile is essentially the setup script for your mini-VM running on the actual VM.

We take the steps in [vm/install.sh](/benmhill/google-cloud-eli5/blob/master/vm/install.sh) and convert it into a [vm/Dockerfile](/benmhill/google-cloud-eli5/blob/master/vm/Dockerfile)


## Build Dockerfile locally

Take a look at the [vm/Dockerfile](/benmhill/google-cloud-eli5/blob/master/vm/Dockerfile)
Run (on OSX) Applications/Docker/Docker Quickstart Terminal

```bash
cd scrappy/vm
docker build --force-rm -t benmhill/scrappy .
docker images
```

IF you mess something up, like if you got `unable to ping registry endpoint https://gcr.io/v0/` you can start wiping images and containers.  And if you want to see what has which IP, try things like

```bash
docker ps # gets the container_name
docker inspect [container_name] | grep IPAddress
docker stop [container_id]
docker rm `docker ps --no-trunc -aq` # removes ALL containers, be careful.
docker images # lists images
docker rmi [the image IDs] # removes the image, but will nicely block you from removing something others depend on.
docker-machine restart default
eval $(docker-machine env default)
```

## Run a Docker container locally

We built a docker image, let's run it.  `docker run -i -p 8080:8080 -rm -t benmhill/scrappy:latest /bin/bash` to (instead of running the CMD at the end) get inside, poke around, and make sure everything can be run. This is also nice for debugging your apt-get commands.  Great, you can run things manually.  Launch it 'for real' with `docker run -i -p 8080:8080 -rm -t benmhill/scrappy:latest`

I need to open up the ports so the container acts like a server.  TODO(benhill)

## Deploy a Dockerfile to Google Cloud

Luckily deploying a container to a Google Cloud project that already has App Engine servlets running on port 80 clobbers it.

```bash
gcloud config set app/use_cloud_build true
gcloud preview app deploy --stop-previous-version

# or maybe

docker-machine create --driver google \
 --google-project google.com:scrappy2 \
 --google-zone us-central1-f \
 --google-machine-type f1-micro \
 --google-machine-image "https://www.googleapis.com/compute/v1/projects/cloud-image-release/global/images/gci-beta-49-7834-60-0" \
 inst-dm-beta60
# --google-preemptible
TODO(benhill)
```