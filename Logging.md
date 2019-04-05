| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: Logging in Acra](Logging in Acra) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Logging configuration

Starting with version [0.77.0](https://github.com/cossacklabs/acra/releases/tag/0.77.0), Acra supports three different logging formats:
* plaintext, 
* [CEF](https://kc.mcafee.com/resources/sites/MCAFEE/content/live/CORP_KNOWLEDGEBASE/78000/KB78712/en_US/CEF_White_Paper_20100722.pdf),
* JSON.


Logging mode and verbosity level can be configured for AcraServer, AcraConnector, and AcraWebConfig in the corresponding `yaml` files or passed as CLI parameter.

Possible meanings for `logging_format` are: `plaintext` or `cef` or `json` (case independent). Verbosity level is enabled by changing `v` to `true`.

To see an example of logging, check out the default configuration of AcraServer in [`acra-server.yaml`](https://github.com/cossacklabs/acra/blob/master/configs/acra-server.yaml#L50).

# Logging output

The default output is `stderr`. Examples of output:

#### plaintext:

Nothing special, the bonus is colour-formatted output when connected to terminal.

```
INFO[2018-04-10T20:03:59+03:00] Starting service                             
INFO[2018-04-10T20:03:59+03:00] Validating service configuration             
INFO[2018-04-10T20:03:59+03:00] Initialising keystore                        
INFO[2018-04-10T20:03:59+03:00] Selecting transport: use Secure Session transport wrapper 
INFO[2018-04-10T20:03:59+03:00] Start listening to connections. Current PID: 66579 
INFO[2018-04-10T20:03:59+03:00] Start listening API: unix:///tmp/acra_api_unix_socket_10004 
INFO[2018-04-10T20:03:59+03:00] Start listening connection: unix:///tmp/unix_socket_10003 
INFO[2018-04-10T20:03:59+03:00] Got new connection to acra-server:
INFO[2018-04-10T20:03:59+03:00] Handle new connection                        
ERRO[2018-04-10T20:03:59+03:00] Can't wrap connection from acra-connector          code=538 error=EOF
```

#### JSON:

JSON log contains many useful fields like: `product` and `versions`, which define Acra components; `timestamp` in RFC3339 and `unixTime` to be compatible with a variety of log analysis tools.<br/>
The log `levels` could be debug/info/warning/error/panic.<br/>
Acra logs both error code and message if an error occurs (`code` and `error` fields respectively).

```
{"level":"info","msg":"Validating service configuration","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.311","version":"0.76"}
{"level":"info","msg":"Initialising keystore","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.311","version":"0.76"}
{"level":"info","msg":"Selecting transport: use Secure Session transport wrapper","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.311","version":"0.76"}
{"level":"info","msg":"Start listening to connections. Current PID: 67309","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.311","version":"0.76"}
{"level":"info","msg":"Start listening API: unix:///tmp/acra_api_unix_socket_10004","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.312","version":"0.76"}
{"level":"info","msg":"Start listening connection: unix:///tmp/unix_socket_10003","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.312","version":"0.76"}
{"level":"info","msg":"Got new connection to acra-server: ","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.386","version":"0.76"}
{"level":"info","msg":"Handle new connection","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.386","version":"0.76"}
{"code":538,"error":"EOF","level":"error","msg":"Can't wrap connection from acra-connector","product":"acra-server","timestamp":"2018-04-10T20:06:31+03:00","unixTime":"1523379991.387","version":"0.76"}
```

#### CEF:

CEF logger is compliant with the [CEF protocol](https://kc.mcafee.com/resources/sites/MCAFEE/content/live/CORP_KNOWLEDGEBASE/78000/KB78712/en_US/CEF_White_Paper_20100722.pdf) revision 16 from July 22, 2010, except the fact that Acra is using custom Dictionary Extension fields (like `unixTime`) because we found them to be very useful for log analysis.<br/>
Pay attention that severity levels range from 0 (debug level) to 10 (panic level), see severity mapping function in [loggin/cef_formatter](https://github.com/cossacklabs/acra/blob/master/logging/cef_formatter.go#L188).

```
CEF:0|cossacklabs|acra-server|0.76|100|Validating service configuration|1|unixTime=1523380315.046
CEF:0|cossacklabs|acra-server|0.76|100|Initialising keystore|1|unixTime=1523380315.046
CEF:0|cossacklabs|acra-server|0.76|100|Selecting transport: use Secure Session transport wrapper|1|unixTime=1523380315.046
CEF:0|cossacklabs|acra-server|0.76|100|Start listening to connections. Current PID: 68099|1|unixTime=1523380315.046
CEF:0|cossacklabs|acra-server|0.76|100|Start listening connection: unix:///tmp/unix_socket_10003|1|unixTime=1523380315.047
CEF:0|cossacklabs|acra-server|0.76|100|Start listening API: unix:///tmp/acra_api_unix_socket_10004|1|unixTime=1523380315.047
CEF:0|cossacklabs|acra-server|0.76|100|Got new connection to acra-server:|1|unixTime=1523380315.133
CEF:0|cossacklabs|acra-server|0.76|100|Handle new connection|1|unixTime=1523380315.134
CEF:0|cossacklabs|acra-server|0.76|538|Can't wrap connection from acra-connector|6|error=EOF unixTime=1523380315.134
CEF:0|cossacklabs|acra-connector|0.76|100|Got new connection to acra-connector:|1|unixTime=1523380315.167
CEF:0|cossacklabs|acra-server|0.76|100|Got new connection to acra-server:|1|unixTime=1523380315.168
```


# Error codes

Most errors logged by Acra have their own error code. You can find the table of error codes in [logging/event_codes.go](https://github.com/cossacklabs/acra/blob/master/logging/event_codes.go). 

We plan to use unique event codes for every system event, not only for errors, but these updates are not ready yet. Currently, the default event code is `100` for all events (except errors).


# Implementing a new logging format

If you think that Acra is missing some handy logging formats, feel free to open an [Issue](https://github.com/cossacklabs/acra/issues) and describe why you think it's important. Alternatively, you can add the required log formatter ([logging folder](https://github.com/cossacklabs/acra/tree/master/logging) is a good place to start) and open a [Pull Request](https://github.com/cossacklabs/acra/pulls).<br/>
We are grateful for contributions.     

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
