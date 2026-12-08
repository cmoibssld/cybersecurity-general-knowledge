FROM alpine:latest

RUN <<EOF
apk update
apk add --no-cache \
  openssh-server \
  openssh-keygen
EOF

# -D: no password prompt. Then replace the "locked" marker (!) by "*":
# no password login possible, but sshd accepts key login.
RUN <<EOF
adduser -D -s /bin/sh appuser
sed -i 's/^appuser:!/appuser:*/' /etc/shadow
ssh-keygen -A
EOF

COPY sshd_config /etc/ssh/sshd_config
COPY public_key/authorized_keys /home/appuser/.ssh/authorized_keys

# sshd refuses keys if these permissions are too open
RUN <<EOF
chown -R appuser:appuser /home/appuser/.ssh
chmod 700 /home/appuser/.ssh \
chmod 600 /home/appuser/.ssh/authorized_keys
EOF

EXPOSE 4242

CMD ["/usr/sbin/sshd", "-D", "-e"]
