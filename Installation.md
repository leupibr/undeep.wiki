As the Django development server shouldn't be used in a productive environment, this pages shows example configurations for _nginx_ and _uwsgi_. Please always consider your environment and adapt the templates to your needs.

## _nginx_ Setup

Ensure you have _nginx_ installed on your system and add a separate configuration for _undeep_ (e.g. `/etc/nginx/conf.d/undeep.conf`)

```nginx
# set the upstream to a socket file
# nginx and the uwsgi service require read/write access to the file!
upstream django {
  server unix:///tmp/undeep.sock;
}

server {
  listen 443;
  ssl on;
  ssl_certificate <PATH_TO_PUBLIC_KEY>;
  ssl_certificate_key <PATH_TO_PRIVATE_KEY>;
  server_name <NAME_OF_THE_SERVER>;
  charset utf-8;

  client_max_body_size 20M;

  # map path for media files like background pictures etc.
  location /media {
    alias <PATH_TO_UNDEEP_INSTALLATION_DIR>;
  }

  # map path for static resources like *.js, *.css files etc.
  location /static {
    root <PATH_TO_UNDEEP_INSTALLATION_DIR>;
  }

  location / {
    uwsgi_pass django;
    include /etc/nginx/uwsgi_params;
  }
}
```
## _uwsgi_ Setup
Ensure you have _uwsgi_ installed in emperor mode and add a vassals file (e.g. `/etc/uwsgi/vassals/undeep.ini`)

```ini
[uwsgi]

chdir           = <PATH_TO_UNDEEP_INSTALLATION_DIR>
module          = undeep.wsgi

env             = SECRET_KEY="<DJANGO_SECRET_KEY>"
# location of uploaded documents, the machine-learning model and the index
env             = MEDIA_ROOT="<PATH_TO_DATA_STORAGE>"

master          = true
processes       = 10
socket          = /tmp/undeep.sock
chmod-socket    = 666
vacuum          = true
```