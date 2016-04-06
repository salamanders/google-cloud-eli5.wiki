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

[[CONTINUE|04-My-First-Container-and-Managed-VM]]