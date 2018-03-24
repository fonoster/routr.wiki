This is still a working in progress. We are currently having some NAT issues while running **Sip I/O** in container environments. Please come back soon for updates.

## Run Environment

Run environment variables are used in the entry point script to render configuration templates. The values of this variables can be specified during docker run, or in kubernetes manifests in the env array.

- SIPIO_EXTERN_ADDR
- SIPIO_LOCALNETS
- SIPIO_DS_PROVIDER
- SIPIO_DS_PARAMETERS
- SIPIO_CONFIG_PATH
- SIPIO_SALT
- SIPIO_EXTERN_ADDR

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
export SIPIO_EXTERN_ADDR=${your host address} && docker-compose up --abort-on-container-exit
```

**Destroying the container**

```bash
docker-compose down
```