# Google Cloud ELI5

Who this project is for: If you have tried running small apps on Google App Engine, and would like to graduate to running a "real" app using the rest of the Cloud Infrastructure.

I'd like to use the cloud - it scales, can run almost any stack, and I like standing on the shoulders of giants.  But... the jump between "dabbling with a servlet running on App Engine" and "building something real" is a huge leap.  Navigating the many options which were built by many different teams requires an immense amount of cloud knowledge - knowledge that the teams building the tools and writing the docs often have to assume everyone already has.

Instead, let's build a 'hard but not impossible' service from the ground up, with each step using more and more of what the Google Cloud provides.  

**Goal: Monitor the visual location of Google Ads on a set of web pages** (but do it in a user friendly way!)

> **Why this particular goal?**  Because it could just as easily be "transcode video clips to vp9" or any other "I need a custom binary that does some processing on stuff, that doesn't fit inside Google App Engine, and now it is time to build a real app."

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

Use the [Cloud Console](https://console.cloud.google.com/) to make a new project "scrappy" 
_use your own name, this one is mine!_

# Project Setup

Start with an empty folder "scrappy"

    mkdir scrappy

and start writing down important info in a scrappy/README.md using your favorite editor. (Sublime? Eclipse? Android Studio?  IntelliJ?  Take that fight outside)

    Project ID: scrappy
    Project number: 22482469032

Install the [gcloud command line tool](https://cloud.google.com/sdk/#Quick_Start) and make sure it is running the latest version (and re-run this every week or so)

    gcloud components update

Why would you NOT use version control, are you insane?  Fortunately each Google Cloud project gives us a private repository for free.

    cd scrappy
    gcloud init 
    gcloud auth login
    git config credential.helper gcloud.sh
    git remote add google https://source.developers.google.com/p/scrappy/
    git push --all google

Fantastic!  We have a nice blank slate.  Don't forget to commit and push when it is working.  You should also add a nice [.gitignore](https://www.gitignore.io/api/osx%2Cwindows%2Clinux%2Csublimetext%2Cintellij%2Ceclipse%2Cnetbeans%2Cappengine%2Csublimetext%2Cjava%2Cpython) to the folder to keep the junk out.

# My First Compute Engine Instance

Compute Engine > VM Instances > Create an Instance

    Name: instance-1
    Zone: us-central1-f // I'm making this up, but hey, latest chip type is better, right?
    Machine type: micro // because I'm cheap AND want to see if it fits!
    Boot disk: Debian GNU/Linux 8.3 (jessie) // the latest Debian.  Why Debian?
    Service Account: ???
    Firewall: ???
    Advanced > Availability policy > Preemptibility = Off // but more on this later

Then install some interesting software, I'm going with the phantomjs headless browser.  SSH into your instance (from the cloud console or the command line) and run

    sudo apt-get update && sudo apt-get dist-upgrade -y
    sudo apt-get install -y bzip2 git libfontconfig1
    PHANTOMJS_VERSION=2.1.1-linux-x86_64
    sudo mkdir -p /srv/var && \
      wget -q -O /tmp/phantomjs-$PHANTOMJS_VERSION.tar.bz2 https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-$PHANTOMJS_VERSION.tar.bz2 && \
      tar -xjf /tmp/phantomjs-$PHANTOMJS_VERSION.tar.bz2 -C /tmp && \
      rm -f /tmp/phantomjs-$PHANTOMJS_VERSION.tar.bz2 && \
      sudo mv /tmp/phantomjs-$PHANTOMJS_VERSION/ /srv/var/phantomjs && \
      sudo ln -s /srv/var/phantomjs/bin/phantomjs /usr/bin/phantomjs
    sudo git clone https://github.com/n1k0/casperjs.git /srv/var/casperjs && \
      sudo ln -s /srv/var/casperjs/bin/casperjs /usr/bin/casperjs
    sudo apt-get clean -y && sudo apt-get autoclean -y && sudo apt-get autoremove -y && \
      sudo rm -rf /usr/share/locale/* && sudo rm -rf /var/cache/debconf/*-old && sudo rm -rf /var/lib/apt/lists/* && sudo rm -rf /usr/share/doc/* 

And open up the instance to HTTP traffic.

    gcloud compute firewall-rules create dev-http --allow tcp:8080,udp:8080 --description="Connect to phantomjs server"

Results in external IP that we can start throwing URLs at

    http:://(The ephemeral IP address listed along with your instance-1 in the cloud console):8080?url=http://espn.com


# TODO

- [x] Single Compute Engine Instance
- [x] Custom binary install
- [x] Setup "dumb" firewall rule to access on 8080 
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

- Data storage in 
 - Bigtable (>1tb)
 - Datastore (general noSQL)
 - Cloud SQL (relational DB)
- Anything for big data processing (BigQuery, Pub/Sub, Dataproc, Dataflow, etc)