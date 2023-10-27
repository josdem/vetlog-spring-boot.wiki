## Health endpoint

https://vetlog.org/actuator/health

Expected output:

```json
{
  "status": "UP"
}
```

## Info endpoint

https://vetlog.org/actuator/info

Expected output:

```json
{
  "build": {
    "artifact": "vetlog-spring-boot",
    "name": "vetlog-spring-boot",
    "time": "${timeStamp}",
    "version": "${currentVersion}",
    "group": "com.jos.dem.vetlog"
  }
}
```

where:
- `${timeStamp}` is the building time
- `${version}` is the latest version

