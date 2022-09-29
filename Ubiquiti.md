# Ubiquiti

* **[UniFi Network Application](#unifi-network-application)**

***

## UniFi Network Application
### Docker Compose
```yaml
version: "3"
services:
  unifi:
    container_name: unifi
    image: ghcr.io/linuxserver/unifi-controller:latest
    restart: unless-stopped
    volumes:
      - /path/to/unifi/run:/etc/services.d/unifi/run
      - /path/to/unifi/agent-ubiquiti.jar:/usr/lib/unifi/agent-ubiquiti.jar
      - /path/to/unifi/agent.conf:/usr/lib/unifi/agent.conf
      - unifi:/config
```

- [linuxserver/unifi-controller](https://github.com/linuxserver/docker-unifi-controller) requires additional configuration, Create `/path/to/unifi/run` with the following
```shell
#!/usr/bin/with-contenv bash

cd /config || exit

if [[ "$(uname -m)" == "armv7l" ]]; then
    # We don't support armhf any more
    sleep infinity
fi

exec \
    s6-setuidgid abc java -javaagent:/usr/lib/unifi/agent-ubiquiti.jar -Dlog4j2.formatMsgNoLookups=true -jar /usr/lib/unifi/lib/ace.jar start;
```

***

### Windows
- Copy `agent-ubiquiti.jar` to `%USERPROFILE%\Ubiquiti UniFi`
- Overwrite `%USERPROFILE%\Ubiquiti UniFi\bin\start.bat` with the following
```batch
cd ..
java -Xmx1024M -javaagent:agent-ubiquiti.jar -jar lib\ace.jar start
```