This is still a working in progress. We are currently having some NAT issues while running **Sip I/O** in container environments. Please come back soon for updates.

## Running with Docker

**Pull the image**

```bash
docker pull fonoster/sipio
```

**To run:**

```bash
docker run -it \
    -p 4567:4567 \
    -p 5060:5060 \
    -p 5060:5060/udp \
    -p 5061-5063:5061-5063 \
    -e SIPIO_EXTERN_ADDR=${your host address} \
    fonoster/sipio
```

## Running with docker-compose

**Pull the image**

```bash
docker-compose pull
```

**To run:**

```bash
export SIPIO_EXTERN_ADDR=${your host address} && docker-compose up
```

**Destroying the container**

```bash
docker-compose down
```