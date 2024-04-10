# Using a Compose File

You can run domain monitor with a compose file. The only import things to keep track of:

| | Value |
| --- | --- |
| Port | 3124 (by default) |
| Volume | /app/data (by default) |

## Example Compose File

```yaml
services:
  dm:
    image: ghcr.io/nwesterhausen/domain-monitor:1
    ports:
      - 127.0.0.1:3124:3124/tcp
    volumes:
      - ./data:/app/data:rw
version: "3.9"
```

This will publish domain-monitor to the server's port at 3124 and maps `./data` to the container's `/app/data` directory (where the config files live).