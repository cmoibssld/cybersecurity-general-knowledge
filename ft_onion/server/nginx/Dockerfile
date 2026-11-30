FROM alpine:latest

RUN <<EOF
apk update
apk add --no-cache \
  nginx 
EOF
# Openrc is a bad option for debuggin: containers normally one foreground process as PID1 with no init systems so info about that process is shown by docker.

COPY nginx.conf /etc/nginx/nginx.conf
COPY html/index.html /var/www/overcompensating/index.html

ENTRYPOINT ["nginx"]
