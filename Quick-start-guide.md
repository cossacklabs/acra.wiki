| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: Quickstart](https://docs.cossacklabs.com/pages/documentation-acra/#quickstart) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Before you start

**Please read the [docs](https://docs.cossacklabs.com/products/acra/)!**          
 
There are some fundamental concepts that we highly advise you to understand before proceeding even with this quick start guide.

**Please pay attention to the [Architecture](Architecture-and-data-flow).**       
- AcraServer and its dependencies should stay on a separate server / virtual machine. 
- AcraConnector can run in a container or under a separate user on the same machine as the main application.

**Choose your way!**      
 
You can:
* [try Acra using Docker](https://github.com/cossacklabs/acra/wiki/Trying-Acra-with-Docker);    
* [install it from the official Cossack Labs repository](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#installing-acra-from-the-cossack-labs-repository); or    
* [install it from the GitHub repository](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#install-acraserver) following the instructions below.    

# Getting started    
## Using Acra with Docker (the recommended way!)
For a really quick start, we recommend trying Acra with Docker first. Using only two commands you will get all Acra components and database up and running, with secure transport layer between them. We prepared several typical infrastructures to play with.

The detailed instructions for installing and operating Acra with Docker can be found in the [Trying Acra with Docker](https://github.com/cossacklabs/acra/wiki/Trying-Acra-with-Docker) documentation page. Bear in mind that this way of using Acra is for testing purposes only and should never be used for real-life production environments. 

If you want to try Acra in your real-life setting, please use the installation instructions below and either install Acra from our [official Cossack Labs repository](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#installing-acra-from-the-cossack-labs-repository) or from the [GitHub Acra repository](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#install-acraserver).

## Installing Acra from the Cossack Labs repository

### Debian / Ubuntu

**1. Import the public key used by Cossack Labs to sign packages:**
```console
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. You may need to install the apt-transport-https package before proceeding:**
```console
sudo apt-get install apt-transport-https
```
**3. Add Cossack Labs repository to your `sources.list`.**
You should add a line that specifies your OS name and the release name:
```console
deb https://pkgs.cossacklabs.com/stable/$OS $RELEASE main
```
* `$OS` should be `debian` or `ubuntu`.
* `$RELEASE` should be one of Debian or Ubuntu release names. You can determine this by running `lsb_release -cs`, if you have `lsb_release` installed.

We currently build packages for the following OSs and RELEASE combinations:

- *Debian "Jessie" (Debian 8)*,
- *Debian "Stretch" (Debian 9)*,
- *Ubuntu Trusty Tahr (Ubuntu 14.04)*,
- *Ubuntu Xenial Xerus (Ubuntu 16.04)*,
- *Ubuntu Artful Aardvark (Ubuntu 17.10)*.

For example, if you are running *Debian 9 "Stretch"*, run:

```console
echo "deb https://pkgs.cossacklabs.com/stable/debian stretch main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```
**4. Reload local package database:**
```console
sudo apt-get update
```
**5. Install the package**
```console
sudo apt-get install acra
```

### CentOS / RHEL / OEL

> Note: We only build RPM packages for x86_64.

**1. Import the public key used by Cossack Labs to sign packages:**

```console
sudo rpm --import https://pkgs.cossacklabs.com/gpg
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. Create a Yum repository file for Cossack Labs package repository:**

```console
wget -qO - https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```
**3. Install the package:**

```console
sudo yum install acra
```

That's all! You've successfully installed Acra.

## Installing from GitHub - Install AcraServer
For each component, you will need the same set of dependencies.

### Installing dependencies

Install the dependencies for Acra:
```
sudo apt-get install git golang libssl-dev make build-essential
```

Set up your `$GOPATH` tp some place where you will store the code.

### Install [Themis](https://www.github.com/cossacklabs/themis) 

```
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
```

### Build the key generator and generate keys

```
go get github.com/cossacklabs/acra/cmd/acra-keymaker
```

Then generate the [keys](https://github.com/cossacklabs/acra/wiki/Key-Management#generating-all-the-acra-keys-in-one-go) and distribute them across the infrastructure.

Remember to generate `ACRA_MASTER_KEY` and assign it to the environmental variable!

### Set up the environment for AcraServer

On a separate machine, create a user for AcraServer:
```
sudo useradd -m acra-server
sudo su acra-server
cd ~/
export GOPATH=`pwd`
```

### Build AcraServer
```
go get github.com/cossacklabs/acra/cmd/acra-server
```
Place `someid.pub`, `someid_storage` and `someid_server` keys to .acrakeys directory for AcraServer.
Now you can finally launch the AcraServer. 

### Launching AcraServer

> Warning. The syntax is subject to change in the nearest version. It currently follows the first production prototype. If you bind anything to this syntax, remember about the possible changes in nearest future.

```
$GOPATH/bin/acra-server --db_host=127.0.0.1
```

If you see error message similar to `"master key is empty"`, it means that you haven't generated `ACRA_MASTER_KEY`, please return to the [Key Generation step](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#build-the-key-generator-and-generate-keys).

> You can complement the command above with `--db_port=5432 -v` to adjust the listener port and add logs to get going quickly. For all the available CLI parameters, please refer to the corresponding section in [How AcraServer works](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works#acraserver-cli-reference).

You can also run with the options from config. You can copy the example config 
(`$REPO_DIR/configs/acra-server.conf` or from GOPATH
`$GOPATH/src/github.com/cossacklabs/acra/configs/acra-server.conf`) or generate it yourself:

```
$GOPATH/bin/acra-server --dump_config --config_file=acra-server.conf
```
Also run:
```
$GOPATH/bin/acra-server --config_file=acra-server.conf
```

#### Logging

```
$GOPATH/bin/acra-server --db_host=127.0.0.1 -v
```

#### Explicit server_id

```
$GOPATH/bin/acra-server --db_host=127.0.0.1 --server_id=some_name
```

It is used as an identifier for Secure Session between AcraConnector and AcraServer and can also be used for checking the correctness of AcraConnector's setup.

#### Listen on a custom port:

```
$GOPATH/bin/acra-server --db_host=127.0.0.1 --incoming_connection_port=3000
```

AcraServer listens to port 9393 by default.

#### Switch PostgreSQL driver to `escape_bytea` (`hex` mode by default)

```
$GOPATH/bin/acra-server --db_host=127.0.0.1 --pgsql_escape_bytea
```

Before PostgreSQL 9, only `escape_bytea` mode was present. Now the `hex` mode is present by default during install.

#### Additional features: 

* [Launching AcraServer in a Zone-aware mode](https://github.com/cossacklabs/acra/wiki/Zones#running-acraserver-in-zone-mode)
* [Controlling AcraServer behaviour with poison records](https://github.com/cossacklabs/acra/wiki/Intrusion-detection#controlling-acraservers-behaviour-with-poison-records)

## AcraConnector

Create a user for AcraConnector:
```
sudo useradd -m acra-connector
sudo su acra-connector
cd ~/
export GOPATH=`pwd`
```

### Build AcraConnector
```
go get github.com/cossacklabs/acra/cmd/acra-connector
```
Put `someid` and `someid_server.pub` keys into .acrakeys directory for AcraConnector.

### Running AcraConnector
```
$GOPATH/bin/acra-connector --acraserver_connection_host=127.0.0.1 --client_id=someid -v
```

If you see error message similar to `"Configuration error: AcraConnector private key .acrakeys/someid doesn't exists"`, it means that you haven't generated keys or keys are place in a wrong folder, please return to the [Key Generation step](https://github.com/cossacklabs/acra/wiki/Quick-start-guide#build-the-key-generator-and-generate-keys).

AcraConnector is now listening on the localhost port **9494**.

## Write an app with AcraWriter

Read the introductory info about AcraWriter [here](https://github.com/cossacklabs/acra/wiki/AcraConnector-and-AcraWriter#acrawriter), or read one of our tutorials: [Django project](https://github.com/cossacklabs/acra/wiki/Tutorial-djangoproject), [RubyGems project](https://github.com/cossacklabs/acra/wiki/Tutorial-rubygems), [Rails project](https://github.com/cossacklabs/acra/wiki/Using-Acra-to-Protect-Your-Rails-App).

Create a user for the app:
```
sudo useradd -m application
sudo su application
cd ~/
export GOPATH=`pwd`
```

Copy AcraServer's public key with suffix `_storage` for the app.
Write your own or adapt our examples to your settings.

```
go get github.com/cossacklabs/acra/examples...
nano src/github.com/cossacklabs/acra/examples/golang/src/example/examples.go
or
nano src/github.com/cossacklabs/acra/examples/ruby/example.rb
or
nano src/github.com/cossacklabs/acra/examples/nodejs/examples_with_zone.js
```     

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
