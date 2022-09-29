# Generic

* **[Command-Line Interface](#command-line-interface)**
* **[Config](#config-agentconf)**

***

## Command-Line Interface
Linux / macOS
```shell
java -javaagent:agent-generic.jar -jar application.jar
```
Windows
```shell
java "-javaagent:agent-generic.jar" -jar application.jar
```

***

## Config (agent.conf)
```hocon
# For debugging purposes.
debug {
    export=false
}
mixin {
    # H2 Database Engine
    h2 {
        # If 'true', patches CVE-2021-42392.
        jndi=true
    }
    # Apache Log4J
    log4j {
        # If 'true', patches CVE-2021-44228.
        jndi=true
    }
}
```