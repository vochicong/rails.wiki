# Mac

    mac/install.sh

# Amazon Linux 2 Docker

Rails dev env based on Amazon Linux, including Node, Chrome, zsh etc.

## Build

    docker-compose -f docker-compose.yml -f amazonlinux/docker-compose.yml build

## Run

    docker-compose -f docker-compose.yml -f amazonlinux/docker-compose.yml up

## Prebuilt docker image

https://hub.docker.com/r/vochicong/rails/