> This is still a working in progress. We are currently having some NAT issues while running **Sip I/O** in Docker. Please come back soon for updates.

## Running with Docker

### Pull lastest

```bash
docker pull fonoster/sipio
```

### Run lastest
```bash
docker run -it -p 5060:5060 -p 5060:5060/udp -e EXTERN_ADDR=192.168.1.2 fonoster/sipio
```

> Make sure you use your host address.

## Running with docker-compose

If you have docker-compose installed, just run

```bash
git clone https://github.com/fonoster/sipio.git
cd sipio
docker-compose build
export EXTERN_ADDR=192.168.1.2 && docker-compose run sipio
```

> Make sure you use your host address

### Destroying the container

```bash
docker-compose down
```