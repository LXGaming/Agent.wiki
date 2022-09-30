# JetBrains

* **[TeamCity](#teamcity)**

***

## TeamCity
### Windows
- Copy `agent-jetbrains.jar` to `C:\TeamCity\bin`
- Create `C:\TeamCity\bin\setenv.bat` with the following
```batch
@echo off
set CATALINA_OPTS=-javaagent:agent-jetbrains.jar
```