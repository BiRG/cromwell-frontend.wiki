***This file is a work in progress. Please do not follow this advice***

The example file in the repo can be used to build a docker image which runs the Cromwell frontend. It will serve over port 8080 using the uWSGI protocol. You can serve the application using a webserver running in another container. This example uses nginx in another container

## Build the image
```bash
docker build -t cromwell-frontend .
```

## Start the image and the proxy
```bash
docker run --name cromwell-frontend -d cromwell-frontend
docker run --name cromwell-frontend-proxy -v /host/path/nginx.conf:/etc/nginx/nginx.conf:ro -d nginx
```

### `nginx.conf`
```nginx
worker_processes 1;
error_log /data/logs/error.log warn;

events {
    worker_connections 4096;
}

http {

    client_max_body_size 4096M;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /data/logs/access.log;

    sendfile on;
    keepalive_timeout 65;
    
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server{
      listen *:80;
      
      location /cromwell {
        include uwsgi_params;
        uwsgi_pass cromwell_frontend:8080;

        proxy_redirect     off;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;
      }
    }
}
```

You will have to do the following for the image to work.