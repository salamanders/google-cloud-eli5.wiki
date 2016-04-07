Everything we did on the server to update the OS, install packages, and install/run our own binaries, is what Containers were born to do.  The dockerfile is the way of defining your container; you can think of it as the runtime environment _on_ the VM, where your app will be running.  Each MVM is a real VM you can ssh to, and on that VM is a docker instance running a sub-environment which is determined by your dockerfile. The dockerfile is essentially the setup script for your mini-VM running on the actual VM.

# Docker Container vs. Google Compute Instance

Feature | Docker Container | Google Cloud Instance
--- |:---:|:---:
Virtual | Y | Y 
Very fast startup time | Y | N
Purchasable unit | N | Y
Simple to spin up for experiments | Y | Y
Isolated "enough" to be secure between multiple | N | Y
Install of packages is OS-specific like apt-get | Y | Y
Runs locally during dev on | Docker Container(s) on your desktop | N/A - maybe more local docker?
Runs globally for prod on |  [container-optimized Google Cloud Instance](https://cloud.google.com/compute/docs/containers/container_vms) or any other cloud | Whatever magic Google uses to run their cloud
CPU / Memory constraints set by | [run command](https://docs.docker.com/engine/reference/commandline/run/) flags | machine type [custom](https://cloud.google.com/custom-machine-types/)
Booted from / Based On | Any [OS Disk Image](https://cloud.google.com/compute/docs/operating-systems/#os-compute-support) | Docker Image (which something compiled)
You configure it with | Dockerfile w/ commands | app.yaml + Startup script
Talks to the outside world using | EXPOSE and -p port:port | firewall config to instance tags

... **so what?**  Why not run containers locally, and use the instances when in the cloud?  OR, why not purchase Container space directly in Google Cloud -- why bother having this additional abstraction layer of running containers on top of your Compute Engine Instance, when the Instance itself makes a decent "box"?

![Google Cloud Stack Options](https://docs.google.com/drawings/d/1aimLPbyzLu1aHlvoig64qZm_X7Up03zdryqxKrY7zcw/pub?w=885&amp;h=199)
[Google Cloud Container Options - Original Doc](https://docs.google.com/drawings/d/1aimLPbyzLu1aHlvoig64qZm_X7Up03zdryqxKrY7zcw/edit)

It turns out that is a nuanced question.  People do run containers locally, or Docker on a Compute Engine instance, or Docker on Google Container Engine (powered by Kubernetes), or their app directly on a Google Compute Engine instance.  

## Docker Advantages, Challenges, and Help

### Advantages

* Write once, run anywhere
* faster to start
* Can run lots of apps, each with their own dependencies, closer together on the same machine

### Challenges
But then you need to worry about
* How do you network the containers together
* What happens when you need more than one VM (how do you schedule a given container onto a VM)
* How to restart dead containers
* Where do you store your data 
* You can't purchase at the "container" level because of security (yet!)
* and a bunch more

### Help!
Sounds difficult.  What does Google provide to make that easier?

* Container Engine provides a general framework
* MVMs provides an opinionated framework for **web app containers**. You **can** run arbitrary containers as long as they listen to health checks on 8080, but it was designed to be a sort of App Engine 2.0, so most of the cool features are for web apps.

# Make a Docker Container
Great, so you decided to go the container route, [good for you](http://www.google.com/trends/explore?hl=en-US&q=Docker,+Compute+Engine&cmpt=q&tz=Etc/GMT%2B7&tz=Etc/GMT%2B7&content=1)!  We take the steps in [vm/install.sh](/benmhill/google-cloud-eli5/blob/master/vm/install.sh) and convert it into a [vm/Dockerfile](/benmhill/google-cloud-eli5/blob/master/vm/Dockerfile)


## Build Dockerfile locally

Take a look at the [vm/Dockerfile](/benmhill/google-cloud-eli5/blob/master/vm/Dockerfile)
Run (on OSX) Applications/Docker/Docker Quickstart Terminal

```bash
cd scrappy/vm
docker build --force-rm -t benmhill/scrappy .
docker images
```

IF you mess something up, like if you got a horrible mess locally, or `unable to ping registry endpoint https://gcr.io/v0/` you can start wiping images and containers - which is great, much easier than reinstalling your whole local dev OS!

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

We built a docker image, let's run it.  `docker run -i -p 8080:8080 -rm -t benmhill/scrappy:latest /bin/bash` to (instead of running the CMD at the end) get inside, poke around, and make sure everything can be run. This is also nice for debugging your apt-get commands.  Great, you can run things manually.  Launch it 'for real' using the command you specified inside of the Dockerfile by snipping off the /bin/bash at the end: `docker run -i -p 8080:8080 -rm -t benmhill/scrappy:latest`

## Deploy a Dockerfile to Google Cloud

The "right" way is to follow the http://kubernetes.io/docs/hellonode/ directions.  Wait!  Before you click, you will need to

* Know what Kubernetes is
* Know what a POD is
* have DOCKER_HOST properly setup
* a GKE cluster running the last version of Kubernetes
* know how to use the kubectl command

wahhhhh.  _Is there an easier way?  If you know one, I'd love some help here._

```bash
gcloud config set app/use_cloud_build true
gcloud preview app deploy --stop-previous-version

# or maybe

docker-machine create --driver google \
 --google-project google.com:scrappy2 \
 --google-zone us-central1-f \
 --google-machine-type f1-micro \
 --google-preemptible
 inst-dm-beta60
# 
TODO(benhill): Making this actually work with ports, etc.
```

`--google-preemptible` is great for experimenting, it will self-destruct in 24 hours.

> Luckily deploying a container to a Google Cloud project that already has App Engine servlets running on port 80 clobbers it.