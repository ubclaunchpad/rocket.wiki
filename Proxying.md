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