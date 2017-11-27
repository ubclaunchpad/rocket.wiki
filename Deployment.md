## Introduction
Rocket runs in a Docker container on a VLing server running Ubuntu. The database also runs in a Docker container on the same host. Rocket is deployed each time a commit is pushed to a git repo located on the server, for which an SSH key is needed.

## Docker Setup
_This section is for reference or for when moving Rocket to a new server. On the current VLing server, Docker is already setup._

Rocket requires Docker be installed on the server it is deployed to. Follow instructions [here](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/) to install.  

Once Docker is installed, we must create some resources for Rocket and the database.  

Create a network.
```
docker network create rocket-net
```

Create a volume for persisting database files.
```
docker volume create pgdata
```

## Deployment
Rocket has two deploy scripts for building and running the app container and the database container respectively. You typically will only need to run the database start script (`start_db.sh`) once. It assumes the Docker network and volume created above already exist.  

Both deploy scripts inject environment variables from files (`.app.env` for the app, `.db.env` for the database), so these files must be created and populated before deployment.  

Rocket is deployed using [Git hooks](https://git-scm.com/book/gr/v2/Customizing-Git-Git-Hooks). The [bare repository](https://stackoverflow.com/questions/37992400/what-is-a-bare-repository-and-why-would-i-need-one) is located at `/var/rocket/rocket.git`. The source is located at `/go/src/github.com/ubclaunchpad/rocket`. There is a `post-receive` hook declared (`/var/rocket/rocket.git/hooks/post-receive`) that checks out the new source code and runs the deploy script whenever a new commit is pushed to the server. 

To deploy to Rocket you must add a new remote to your local Git repository. (Make sure you have SSH access to the server first.)
```
git remote add prod ssh://root@rocket.ubclaunchpad.com/var/rocket/rocket.git
```

Once this is setup, you can deploy to production. It will take around 30 seconds to deploy because a new Docker container must be built each time.
```
git push prod
```