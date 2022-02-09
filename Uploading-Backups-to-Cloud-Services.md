Bedrockifier doesn't handle uploading files to cloud services for you, instead focusing on making the snapshots accessible for local restores in the case of a corrupted world.

One approach to upload these is to use the `linuxserver/duplicati` docker container to do regular uploads to your preferred service. This is the approach I take so that other services can also be included in some of these uploads. 

An example configuration to use in a docker-compose.yml file would look like:

```
  duplicati:
    image: ghcr.io/linuxserver/duplicati
    container_name: duplicati
    environment:
      - PUID=1000
      - PGID=1001
      - TZ=America/Los_Angeles
      - CLI_ARGS= #optional
    volumes:
      - /home/user/duplicati/config:/config
      - /home/user/duplicati/backups:/backups
      - /home/user/minecraft/backups:/source/bedrock
    ports:
      - 8200:8200
    restart: unless-stopped
```