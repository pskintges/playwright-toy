FROM mcr.microsoft.com/playwright:v1.61.1-jammy
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y unzip curl \
 && curl -sS https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o /tmp/awscliv2.zip \
 && unzip -q /tmp/awscliv2.zip -d /tmp && /tmp/aws/install \
 && rm -rf /tmp/aws /tmp/awscliv2.zip /var/lib/apt/lists/*
