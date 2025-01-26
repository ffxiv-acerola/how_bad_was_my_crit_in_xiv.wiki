Supervisor and Nginx are used to set up a web server. 

## Supervisor
Two gunicorn instances are ran, one for the site (8000) and one for the error tracking dashboard (8001). These are managed using supervisor and are saved in `/etc/supervisor/conf.d/crit_app.conf`. 

```ini
[program:crit_app]
directory=%(ENV_CRIT_APP_DIR)s
command=%(ENV_GUNICORN_PATH)s -w %(ENV_CRIT_APP_WORKERS)s -b 0.0.0.0:8000 crit_app.app:server
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
stderr_logfile=%(ENV_CRIT_APP_DIR)s/logs/crit_app.err.log
stdout_logfile=%(ENV_CRIT_APP_DIR)s/logs/crit_app.out.log

[program:crit_app_errors]
directory=%(ENV_CRIT_APP_DIR)s
command=%(ENV_GUNICORN_PATH)s -w %(ENV_CRIT_APP_ERRORS_WORKERS)s -b 0.0.0.0:8001 crit_app.errors_app:error_server
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
stderr_logfile=%(ENV_CRIT_APP_DIR)s/logs/crit_app_errors.err.log
stdout_logfile=%(ENV_CRIT_APP_DIR)s/logs/crit_app_errors.out.log
```

The error tracking dashboard is password-protected using `dash-auth` since it updates the error tables. Run/update using

```sh
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start crit_app
sudo supervisorctl start crit_app_errors
```


## Nginx config

A local web server with both the public-facing and private error dashboard can be ran simultaneously using Nginx to forward ports 8000 and 8001.

Create `/etc/nginx/sites-available/crit_app`

For **local testing**, the site will be accessible via http://localhost/analysis

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /errors/ {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Production server

For the production server, the Nginx config is:

```nginx
server {
    listen 80;
    server_name www.howbadwasmycritinxiv.com howbadwasmycritinxiv.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /errors/ {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    if ($host = www.howbadwasmycritinxiv.com) {
        return 301 https://$host$request_uri;
    }

    if ($host = howbadwasmycritinxiv.com) {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name www.howbadwasmycritinxiv.com howbadwasmycritinxiv.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /errors/ {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    ssl_certificate /etc/letsencrypt/live/howbadwasmycritinxiv.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/howbadwasmycritinxiv.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    listen 443 ssl;
    server_name elglobe_snow_service;
    server_tokens off;

    ssl_certificate /etc/letsencrypt/live/howbadwasmycritinxiv.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/howbadwasmycritinxiv.com/privkey.pem;
}

server {
    listen 80;
    server_name www.howbadwasmycritinxiv.com howbadwasmycritinxiv.com;
    return 404; # managed by Certbot
}
```

Then link to available sites
```sh
sudo ln -s /etc/nginx/sites-available/crit_app /etc/nginx/sites-enabled/
```

Test the Nginx configuration:

```sh
sudo nginx -t
```

Restart Nginx to apply the new configuration:

```sh
sudo systemctl restart nginx
```