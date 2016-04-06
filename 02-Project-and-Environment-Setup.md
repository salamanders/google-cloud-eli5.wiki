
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

[[CONTINUE|03-Running-on-Compute-Engine]]