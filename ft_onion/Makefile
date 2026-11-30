NAME = "ft_onion"
COMPOSE = "./docker-compose.yml"

all: build run show-address

build:
	docker compose -f $(COMPOSE) build --no-cache

run:
	docker compose -f ${COMPOSE} up -d

show-address:
	docker exec -it tor_onion cat /var/lib/tor/overcompensating/hostname

log:
	docker compose logs

ps:
	docker compose ps

down:
	docker compose -f $(COMPOSE) down

clean:
	-docker compose -f $(COMPOSE) down --rmi all --remove-orphans

re: clean all
