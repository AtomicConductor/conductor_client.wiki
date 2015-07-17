### App Launches Instances

**What does this mean?**  
Previously, conductor was monitored for new jobs by a daemon running in the cloud. This was subject to the failures of the instance it was running on. It also made it difficult for us to test new features!  

**What did you change?**  
Now the app is handling the watching for pending jobs and uploads. It also handles the deployment of startup scripts to initialize render machines.

**How does this affect me?**  
It doesn't! (hopefully)

**Why are you telling me then?!**  
You know, transparency. Also if you notice anything funny happening, let us know. :)
