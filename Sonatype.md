# Sonatype

* **[Nexus Repository Manager](#nexus-repository-manager)**
* **[Config](#config-agentconf)**

***

## Nexus Repository Manager
### Docker Compose
```yaml
version: "3"
services:
  nexus:
    container_name: nexus
    environment:
      - INSTALL4J_ADD_VM_PARAMS=-Xms1024m -Xmx2703m -XX:MaxDirectMemorySize=2703m -Djava.util.prefs.userRoot=/nexus-data/javaprefs -javaagent:agent-sonatype.jar
    image: sonatype/nexus3:latest
    restart: unless-stopped
    volumes:
      - /path/to/nexus/agent-sonatype.jar:/opt/sonatype/nexus/agent-sonatype.jar
      - /path/to/nexus/agent.conf:/opt/sonatype/nexus/agent.conf
      - /path/to/nexus/data:/nexus-data
```

***

## Config (agent.conf)
```hocon
# For debugging purposes.
debug {
    export=false
}
mixin {
    # Sonatype Nexus Repository Manager
    nexus {
        # If 'true', enables anonymizer patches.
        anonymize=true
        # If set, replaces the 'Uploader's IP Address' of all assets with the specified value.
        anonymize-ip="127.0.0.1"
        # If set, replaces the 'Uploader' of all assets with the specified value.
        anonymize-name=anonymous
    }
}
```