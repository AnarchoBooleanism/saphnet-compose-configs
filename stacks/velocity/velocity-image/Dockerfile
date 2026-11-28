FROM itzg/mc-proxy:java25@sha256:7ea354d06d52a6b8d42c7afb221bd239bcd932feeab991cc3118fe8ffbd19056

# Create welcome messages
ENV ENV="/etc/profile"
COPY welcome.sh /etc/profile.d/welcome.sh
# Since bash won't read /etc/profile
RUN cat /etc/profile.d/welcome.sh >> /etc/bash.bashrc