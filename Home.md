# Google Cloud ELI5

Who this project is for: If you have tried running small apps on Google App Engine, and would like to graduate to running a "real" app using the rest of the Cloud Infrastructure.

I'd like to use the cloud - it scales, can run almost any stack, and I like standing on the shoulders of giants. But... the jump between "dabbling with a servlet running on App Engine" and "building something real" is a huge leap. Navigating the many options which were built by many different teams requires an immense amount of cloud knowledge - knowledge that the teams building the tools and writing the docs often _have_ to assume everyone already has, or it would take forever to re-explain each time.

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

[[CONTINUE|02-Project-and-Environment-Setup]]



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