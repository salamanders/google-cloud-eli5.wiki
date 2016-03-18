# Google Cloud ELI5

Who this project is for: If you have tried running small apps on Google App Engine, and would like to graduate to running a "real" app using the rest of the Cloud Infrastructure.

I'd like to use the cloud - it scales, can run almost any stack, and I like standing on the shoulders of giants. But... the jump between "dabbling with a servlet running on App Engine" and "building something real" is a huge leap. Navigating the many options which were built by many different teams requires an immense amount of cloud knowledge - knowledge that the teams building the tools and writing the docs often _have_ to assume everyone already has, or it would take forever to re-explain each time.

![I have no idea dog](https://raw.githubusercontent.com/wiki/benmhill/google-cloud-eli5/wiki/no_idea_google_cloud.png)

For a beginner like me, here is what I went through to build a 'hard but not impossible' service from the ground up, with each step using more and more of what the Google Cloud provides.

**Goal: Monitor the visual location of Google Ads on a set of web pages**
(but do it in a user friendly way!)

> **Why this particular goal?** Because it could just as easily be "transcode video clips to vp9" or any other "I need a custom binary that does some processing on stuff, that doesn't fit inside Google App Engine, and now it is time to build a real app."


| We want | Which implies we need |
| --- | --- |
| Spreadsheets instead of a custom UI | oAuth access to read/write sheets |
| rendering the web pages | [phantomjs](https://github.com/ariya/phantomjs) run as a custom binary somewhere |
| doing it the "right" way | ??? |

No problem!  That means we need at the minimum

1. User registers a spreadsheet of URLs
1. Scheduler sends those URLs to a page renderer
1. renderer gathers stats and a screenshot
1. system store stats back to spreadsheet
1. system store screenshot somewhere, and save a link to it in the spreadsheet



# Project Setup

> Level the playing field.  If you have never dabbled in App Engine, go try it.  [Eclipse Mars.2](https://eclipse.org/downloads/) + [Google Eclipse Plugin 4.4](https://developers.google.com/eclipse/docs/getting_started) is a decent way to start, you can get a Servlet running on appspot.com in ~4 minutes.  Or, a [Python app in ~5 minutes](https://cloud.google.com/appengine/docs/python/).

Use the [Cloud Console](https://console.cloud.google.com/) to make a new project "scrappy" 
_use your own name, this one is mine!_

Start with an empty folder "scrappy"

    mkdir scrappy

and start writing down important info in a scrappy/README.md using your favorite editor. (Sublime? Eclipse? Android Studio?  IntelliJ?  Take that fight outside)

    Project ID: scrappy
    Project number: 22482469032

Install the [gcloud command line tool](https://cloud.google.com/sdk/#Quick_Start) and make sure it is running the latest version (and re-run this every week or so)

```bash
gcloud components update
```

Why would you NOT use version control, are you insane?  Fortunately each Google Cloud project gives us a private repository for free if you don't want to use github.

```bash
cd scrappy
gcloud init 
gcloud auth login
git config credential.helper gcloud.sh
git remote add google https://source.developers.google.com/p/scrappy/
git push --all google
```

Fantastic!  We have a blank slate.  Don't forget to commit and push whenever it is working.  _I'm too lazy to remember git commands so I create an Eclipse project in that folder and use Eclipse's git integration. You should also add a nice [.gitignore](https://www.gitignore.io/api/osx%2Cwindows%2Clinux%2Csublimetext%2Cintellij%2Ceclipse%2Cnetbeans%2Cappengine%2Csublimetext%2Cjava%2Cpython) to the root folder to keep the junk out._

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

# Managed Virtual Machines and Containers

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


# TODO

- [x] Single Compute Engine Instance
- [x] Custom binary install
- [x] Setup "dumb" firewall rule to access on 8080 
- [ ] 80, not 8080
- [ ] oAuth2
- [ ] Improve on single instance ephemeral IP addresses
- [ ] Managed VMs and Containers
- [ ] Providing the phantomjs service as an actual API
- [ ] Load balancing, clusters, networks, sub-networks
- [ ] Securing (HTTPS, require auth, etc)
- [ ] Task queues or however we scale the load
- [ ] Deployment manager, maven, app.yaml vs Dockerfile vs. pom.xml
- [ ] Mobile

# Not part of this project

- Data storage in Bigtable (>1tb), Datastore (general noSQL),  Cloud SQL (relational DB)
- Anything for big data processing (BigQuery, Pub/Sub, Dataproc, Dataflow, etc)