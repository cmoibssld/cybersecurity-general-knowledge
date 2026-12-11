# Ft_Onion

The goal of this project is to create a web page and make it accessible from the Tor net-
work by creating a hidden service. The hidden service is a web service that hides
on the Tor network.
There should be a way to connect to ssh through Tor also.

## Technicalities

-> A multi-container architecture. One service = one container
-> Using arch in the containers, because I want to try something lighter
-> Using nginx to serve the webpage
Ssh inside a container is never done, usually docker exec -it is used to generate commands. But it's implemented here for educationnal purpose.


## Usage

### Prerequisites
Docker must be installed.
Tor must be installed.
The public ssh key of the host, must be copied inside the ./ssh/public_key/ folder.


### Commands
Built and run the containers
```bash
make
```
Underlying commands:
docker compose build + docker compose up

See the containers logs
```bash
make log
```

Take down the whole
```bash
make down
```

Destroy the containers and their images
```bash
make clean
```

Rebuild the containers from scratch
```bash
make re
```

The containers should be accessible on XXXXXXX.onion[xxxxx.onion]. To show this address, just do:
```bash
make show-address
```
Underlying command: docker exec -it tor_onion cat /var/lib/tor/overcompensating/hostname
