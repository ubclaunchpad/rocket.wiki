## Service Architecture
Rocket runs as a system service on a Digital Ocean Droplet running Ubuntu. Rocket is deployed each time a commit is pushed to a git repo located on the server, for which an SSH key is needed.

The bare repository is located at `/var/rocket/rocket.git`. The source is located at `/go/src/github.com/ubclaunchpad/rocket`. When a new commit is pushed to the bare repository, it checks out the latest changes in Git, rebuilds the binary, and restarts the Rocket service.

The Rocket service is a simple `systemd` service, located at `/etc/systemd/system/rocket.service`, which simply populates the environment and runs the Rocket binary.

## Proxying
Rocket runs on port 8080, which is blocked by the DigitalOcean firewall. To access Rocket, we use Nginx to proxy connections from port 80 to 8080.

The configuration file, located at `/etc/nginx/nginx.conf`, looks like:
```
events {}

http {
    server {
        location / {
            proxy_pass http://localhost:8080;
        }
    }
}
```