| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: AcraWebConfig](https://docs.cossacklabs.com/pages/documentation-acra/#acrawebconfig) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## About AcraWebConfig
AcraWebConfig is a lightweight HTTP web server for managing AcraServer's certain configuration options.

> Note: Acra components can be configured via [config files](https://github.com/cossacklabs/acra/tree/master/configs), the main goal of AcraWebConfig is to provide the alternative, more simple, means for configuration.

![](Images/acra-webconfig-interface.png)

The interface of AcraWebConfig consists of the following elements:
 
* **AcraServer Settings** — managing AcraServer's settings.    
* **AcraCensor** (Coming soon) — firewall/Intrusion detection settings.    
* **Zones** (Coming soon) — managing Zone keys.    

### Setup
* [Build the AcraServer environment](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#build-the-key-generator-and-generate-keys)
* Get and build AcraWebConfig.
```
go get github.com/cossacklabs/acra/cmd/acra-webconfig
```
*  AcraWebConfig uses HTTP API requests to get data from AcraServer and to change its settings. Using CLI-parameters (`--destination_host`, `--destination_port`), you can point it to AcraServer.
*  By default, AcraWebConfig accepts requests at localhost:8000. Use `--incoming_connection_host` and `--incoming_connection_port` to change this default preset.
 
You can create a SSH-tunnel to get access to the remote port:
```
ssh -L8000:localhost:8000 <acra-server>
```
* To provide additional security, AcraWebConfig uses basic authentication. 
Its control option is `--auth_mode`. Possible values are:
  * auth_on — basic authentication is on (default).     
  * auth_off_local — basic authentication is on for non-local requests (out of the range of 127.0.0.1/localhost).    
  * auth_off — basic authentication is turned off.    
  
Users/passwords are stored in an encrypted file and are managed by `acra-authmanager` utility:
  
```go get github.com/cossacklabs/acra/cmd/acra-authmanager```
  
To add user/password:  
```
cd $GOPATH
$GOPATH/bin/acra-authmanager --set --user=<user> --password=<password>
```
To remove user/password:
```
cd $GOPATH
$GOPATH/bin/acra-authmanager --remove --user=<user>
```
  
Encrypted user/password-storage is stored in ```config/auth.keys```, use `--file` to change this.
  
> Note: We encrypt auth the storage with .acrakeys/auth_key that is auto-generated at the first run of acra-authmanager.

### Usage    
Open the AcraWebConfig HTTP endpoint in your browser.

In **AcraServer settings** you can save settings — AcraServer will be gracefully restarted while applying new options via a config file. AcraWebConfig rewrites config file with new values.

> Note: If you want to use AcraWebConfig's *AcraServer settings* you should avoid using command line options for AcraServer as they have higher priority than the config file.
    
| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|