# Running as a Container

The easiest way to run domain-monitor is with a container, via Docker or Podman.

Container images are available on both [ghrc.io](https://github.com/nwesterhausen/domain-monitor/pkgs/container/domain-monitor) and [docker.io](https://hub.docker.com/repository/docker/nwesterhausen/domain-monitor), for convenience. 

## Example

To get started, run the server and it can be configured on the web interface:

```sh
podman run -p 127.0.0.1:3214:3214 -v ./data:/app/data ghcr.io/nwesterhausen/domain-monitor:1
```

Access domain-monitor on http://localhost:3124/ and you can go to configuration to set up SMTP settings, add domains, and choose your alert preferences.

These settings are saved to files in the "data" directory.