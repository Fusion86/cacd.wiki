Install [VcXsrv](https://sourceforge.net/projects/vcxsrv/) and start a session. Click the checkbox with "Allow all unauthorized access" or something like that.

Run directly with docker.
```sh
docker run --rm -ti --net=host -e DISPLAY=host.docker.internal:0.0 -it tudelft-space-cacd /bin/bash
```

Or create a docker-compose.yml file and start with `docker compose up -d`.
```yml
services:
  cacd:
    image: tudelft-space-cacd
    tty: true
    restart: unless-stopped
    environment:
      - DISPLAY=host.docker.internal:0.0
    volumes:
      - ./projects:/projects
      - ./process:/cacd/share/lib/process
```