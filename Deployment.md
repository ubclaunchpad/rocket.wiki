Rocket runs as a system service on a Digital Ocean Droplet running CentOS. Rocket is deployed each time a commit is pushed to a git repo located on the server, for which an SSH key is needed.

There are three files involved in deploying Rocket.
1. `$ROCKET_PATH/.git/hooks/post-receive` is a shell script that automatically runs when a new commit is received. It rebuilds Rocket based on the latest commit and tells the system to restart the Rocket service.
2. `/etc/systemd/system/rocket.service` is a service file that describes the Rocket service. It specifies how to execute Rocket.
3. `$ROCKET_PATH/start.sh` is a shell script that is called when the Rocket service is started. It populates the environment based on `$ROCKET_PATH/.env` and runs the Rocket executable.

Note that while git pushes automatically rebuild Rocket, they do not install dependencies. If you add a new dependency to Rocket, you must run `make deps` manually.