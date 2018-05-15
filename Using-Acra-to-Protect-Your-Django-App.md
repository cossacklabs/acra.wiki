# Using Acra to Protect Your Django App
> This tutorial is an extensive step-by-step guide for those who have never used Themis and Acra before. If you have had some experience in using Themis/Acra, you can find a [much shorter version](https://github.com/cossacklabs/acra/wiki/Tutorial-djangoproject) in our GitHub Wiki. If it’s your very first encounter with Acra, keep reading.

## Intro
Acra is database security suite, which protects you against data leaks and many typical application threats through strong selective encryption and intrusion detection capabilities. 
It is built on our [Themis](https://www.cossacklabs.com/themis/) cryptographic library with extreme security and usability for developers in mind.

Acra is most useful for:

- Selective protection of sensitive data, 
- Autosharded databases,
- Microservices,
- Situations with severe time constraints (aka burning deadlines).

Acra is developer-oriented, with convenient infrastructure, and it easily provides strong security and full granular control of your data. 

Acra consists of:

- AcraServer - a separate daemon that runs in an isolated environment (separate virtual machine or physical server), which is responsible for holding all the secrets required to decrypt the data and for actually decrypting this data.
- AcraWriter - a client-side library, which integrates into the app flow either through ORM or directly, and provides the means to encrypt the sensitive data via generating AcraStructs.
- AcraProxy - a client-side daemon that runs under a separate user / in a separate container, and which acts as a database listener that redirects all the queries to AcraServer and feeds the results back to the app.
 
[[https://raw.githubusercontent.com/wiki/cossacklabs/acra/Images/acra_simple_scheme.png]]

This tutorial guides you through a typical process of integrating Acra into a Python web app. More specifically - into an app running on Django framework using a popular example many Django users start their development journey with - [djangoproject.com](https://github.com/django/djangoproject.com) repository. We’ll integrate Acra into it to provide cryptographic protection of blog posts.

## Security model
Acra provides selective encryption and only protects the records you want to protect. 
With AcraWriter, the records to be encrypted are wrapped in a function that outputs an AcraStruct (cryptographic container decryptable by AcraServer). AcraStruct is then stored in a database.

In Acra’s threat model, we assume that anything but AcraServer can be compromised and that any piece of data can leak outside. For Acra to stay secure, only AcraServer must stay secure. However, if AcraServer is compromised, the whole implementation of Acra will make no sense. 

With Acra we strive to provide 2 main programmatic security guarantees: 

- G1: Even if all the other parts of the system are compromised, as long as AcraServer is secure, the attacker won’t collect enough data for decryption of the protected materials (database entries in our case). 


- G2: If the attacker alters the app’s behaviour in such a way that makes it request all the protected (encrypted) data from the database, AcraServer detects it and reacts accordingly by triggering pre-set alarms and panic blocks. This is currently carried out with the help of poison records in the database, which would never have been called up - except for an event of a hack/breach. In the future, more intrusion detection features besides poison records are planned.

If it is explicitly stated that the output for Zone ID must precede the AcraStruct, Acra Server will search for certain strings called [Zone IDs (“Zones”)](https://github.com/cossacklabs/acra/wiki/Zones) when analysing the database output stream. 
Zones let Acra know that within this record a private key corresponding to the Zone ID should be used for the actual decryption of AcraStructs.  

Zones are the way to cryptographically compartmentalise records in an already-encrypted environment. They rely on different private keys on the server side. When using Zone keys, you get an additional 3rd guarantee:

- G3: If the attacker manages to compromise the system and modify the app to extract all the records protected by Zone keys, he/she will have to reverse-engineer both the storage model and the Zone identification to be able to request all of them correctly.

## Deploying infrastructure 
In a perfect world, you’d be running different elements of Acra, as well as your database, on 3 separate machines - one for PostgreSQL, one for AcraServer, and one for AcraProxy + AcraWriter + your Django web app. This implies an immediate introduction of Acra into a real production setting, which we realise is far from a realistic course of events (at least on your very first try of Acra). So this tutorial is more focused on the things you can hands-on try out and tinker with on just 2 or even 1 machine through the creation of different users and containers (i.e. Docker, a test-only implementation of which for Acra is [described](https://github.com/cossacklabs/acra/wiki/Using-Acra-to-Protect-Your-Django-App/_edit#if-you-want-to-try-acra-in-containers-first) in the end of this tutorial). 

In this detailed architectural scheme we see how components of Acra, application, and database relate and interact with each other:
[[https://github.com/cossacklabs/acra/wiki/Images/acra-entities.png]]

Put simply, the application talks to AcraProxy. AcraProxy pretends to be a database listener that uses standard PostgreSQL protocol and send the request to AcraServer using [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) (socket protection protocol). AcraServer sends a request to the database using the regular PostgreSQL protocol and receives an answer.
If AcraServer detects the presence of AcraStruct while parsing the answer, it attempts to decrypt it and replace AcraStruct with a plaintext result in the answer (if decryption is unsuccessful, AcraServer will forward the answer as is). AcraServer returns the data to AcraProxy which returns it to the application.
If Zones are used, AcraServer will use a corresponding private key to decrypt the next detected AcraStruct upon detecting ZoneID. AcraServer will ignore the AcraStruct if no Zone ID is detected before the AcraStruct.

All the dependencies mentioned in this tutorial need to be installed on all the machines/containers running Acra (or for both separate users of AcraServer and AcraProxy), unless it’s explicitly specified that some Acra components should only be installed for a separate user/machine running AcraServer or AcraProxy. All the commands starting with 'go' are meant to be executed from 'acra' folder (the folder with the repository code) on any machine.

In this tutorial, we assume that you have a fully operational [PostgreSQL](https://www.postgresql.org/docs/8.0/static/tutorial.html) (as Acra transfers and receives data “as is” to and from PostgreSQL database and then processes it - parses the messages - according to the PostgreSQL protocol) and operate on Linux machines (with Python environment and Django framework installed).
It’s also crucial that you have libssl-dev installed with libcrypto.so in `$PATH` before proceeding. 

> Note that before PostgreSQL 9, only `escape_bytea` mode was present. Now the `hex` mode is used by default. If your PostgreSQL uses `escape_bytea`, set this parameter during the installation process using the following command:
`$GOPATH/bin/acraserver --db_host=127.0.0.1 --escape_bytea`

This might seem daunting, but in reality, Acra is easy to install. Let’s go!

### Step 1. Install GoLang dependencies:
    sudo apt-get install git golang libssl-dev make build-essential   
and set your `$GOPATH` to the place where you will store the code.

### Step 2. Install [Themis](https://www.github.com/cossacklabs/themis):

    git clone https://github.com/cossacklabs/themis.git
    cd themis
    make
    sudo make install

### Step 3. Build keygenerator:

    go get github.com/cossacklabs/acra/cmd/acra_genkeys

It’s preferable to build the keygenerator and generate the keys on the machine that’s going to host AcraServer. This is the secure way to deal with the keys, as according to Acra’s threat model, we expect that any data stored outside of AcraServer can be compromised.  Which is why we strongly advise against using all the components of Acra on a single machine (i.e. with the help of Docker containers) for anything more serious than testing and tinkering. 

### Step 4. Generate the transport, storage keys, and master key
Generate master key for AcraServer:
```
$GOPATH/bin/acra_genkeys --master_key=master.key    
``` 

Export the key to the environment variable in `base64` format:
```
export ACRA_MASTER_KEY=`cat master.key | base64`
```
Generate transport keys for AcraServer:
```
$GOPATH/bin/acra_genkeys --client_id=yourID --output_public=/path/to/public/keys --acraserver
```

Generate storage keys for AcraWriter:
```
$GOPATH/bin/acra_genkeys --client_id=yourID --output_public=/path/to/public/keys --storage
```

```
.acrakeys/yourID_server
.acrakeys/yourID_server.pub
.acrakeys/yourID_storage
.acrakeys/yourID_storage.pub
```
Here `yourID` is a placeholder for the ID name of your choice. You’re allowed to use 5-256 symbols (inclusively) that include Latin symbols, numbers, “-” (minus symbol), “_” (underscore), and “ ” (space).

The generator will generate and place the keys into the .acrakeys directory (you can change this with `--output` argument).

For a few minutes, let the keys rest where they are - they will be necessary after you have installed AcraServer, AcraProxy, and AcraWriter (visit our [Wiki](https://github.com/cossacklabs/acra/wiki) if you’d like to read more about the [keys](https://github.com/cossacklabs/acra/wiki/Key-Management)).

### Step 5. Build AcraServer  

The installation starts with adding a new user for AcraServer:

    sudo useradd -m acraserver
    sudo su acraserver
    cd ~/
    export GOPATH=`pwd`

Now build AcraServer:

    go get github.com/cossacklabs/acra/cmd/acraserver

AcraServer should have AcraProxy's public transport key,  and  Acra Server's public transport key must be given to AcraProxy.This is necessary for accepting connections via Secure Session from clients.

Put `.acrakeys/yourID.pub` + `.acrakeys/yourID_server` + `.acrakeys/yourID_storage` into AcraServer’s key folder with proper permissions (folder 700, private keys 600 - permissions are assigned during the generation process, and permissions for AcraProxy and AcraWriter keys are the same).

Before launching AcraServer, you need to perform a number of steps.
* Generate a master key in the `base 64` format:      
```
export ACRA_MASTER_KEY=`cat master.key | base64`
``` 
* Create a folder for public keys:    
```    
mkdir /path/to/public/keys
chmod o+rw /path/to/public/keys
```          
* Generate transport keys for AcraServer:
```
$GOPATH/bin/acra_genkeys --client_id=yourID --output_public=/path/to/public/keys --acraserver    
```    
* Generate storage keys for one client:
```
acra_genkeys --storage --client_id=yourID --output_public=/path/to/public/keys
```    
* Copy the proxy key into the Acra's folder ()this step should be performed after the AcraProxy keys are generated):
```
cp /path/to/public/keys/client.pub .acrakeys/
```

Launch AcraServer with:

    $GOPATH/bin/acraserver --db_host=127.0.0.1

The command above can be complemented with `--db_port=5432 -v` to adjust the listener port and to add logs quickly. There are more parameters available, and you can find them in our [Wiki](https://github.com/cossacklabs/acra/wiki/How-AcraServer-works#acraserver-cli-reference), but for the present goal - namely, for an easy integration of Acra into a Django app, the default parameters will do.

You can also run with the options from config. Copy the example config:
    $REPO_DIR/configs/acraserver.conf
or from `$GOPATH/src/github.com/cossacklabs/acra/configs/acraserver.conf`)

Or generate the config yourself:

    $GOPATH/bin/acraserver --dumpflags > acraserver.conf

and run:
    
    $GOPATH/bin/acraserver --config=acraserver.conf

Proper logging is set with:

    $GOPATH/bin/acraserver --db_host=127.0.0.1 -v

You’ll also need an explicit server_id that is used as an identifier for Secure Session between AcraProxy and AcraServer:

    $GOPATH/bin/acraserver --db_host=127.0.0.1 --server_id=server_id_name_of_your_choice

If you changed the server ID to some server_id_name_of_your_choice, specify this ID for AcraProxy using:

    $GOPATH/bin/acraproxy.go --acra_id=server_id_name_of_your_choice

By default, AcraServer listens on port 9393, but you can set a custom port (just don’t forget to follow the instructions on specifying a custom port for AcraProxy further in this tutorial) if there is a need:

    $GOPATH/bin/acraserver --db_host=127.0.0.1 --port=3000

Here “3000” is the customizable part.

### Step 6. Build AcraProxy
AcraProxy should run under a separate user on the same machine as your Django web app (or in a separate container for testing purposes). All the database requests need to be directed to AcraProxy, which then pretends to be a database listener (a local proxy) and relays all the requests to AcraServer (on a separate machine/in a separate container), listens back and returns the responses to the app. 

Install AcraProxy:

    go get github.com/cossacklabs/acra/cmd/acraproxy

Put `.acrakeys/yourID` + `.acrakeys/yourID_server.pub` to AcraProxy’s key folder (`.acrakeys` or anything you chose in `--output`). AcraProxy’s own public key should already have been given to AcraServer to establish [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) connection. Pre-shared public keys enforce maximum secrecy and easy-to-manage authentication, and - as you can see - require minimal intervention on your side or into your code for successful implementation.

Next, you need to:
* Create a user for AcraProxy:
```
sudo useradd -m acraserver
sudo su acraserver
cd ~/
export GOPATH=`pwd`
```    
* Generate a master key:     
```
$GOPATH/bin/acra_genkeys --master_key=master.key
```     
* Export the master key in the `base64` format:
```
export ACRA_MASTER_KEY=`cat master.key | base64`
```          
* Generate AcraProxy's key and a public key into a shared folder.    
* Copy the AcraProxy's key into the AcraProxy's key:
```
cp /path/to/public/keys/client_server.pub .acrakeys/
```

Now you can initialise AcraServer.
Upon launch with the default settings, AcraProxy will start listening on port 9494 and will attempt to connect to AcraServer on port 9393. To initialise, use:

    bin/acraproxy --acra_host=127.0.0.1 --client_id=yourID -v

Let’s change the port AcraProxy is listening on:

    $GOPATH/bin/acraproxy --client_id=client_name --acra_host=acra.server.host --port=5432

Now AcraProxy will be listening on port **5432** (your custom port).
This is important if you want the launch of AcraProxy to be transparent for the app (if your app connected to PostgreSQL on **5432**).

You can also launch AcraProxy with the options from example config - just copy it from:

    $REPO_DIR/configs/acraproxy.conf

or from:

      $GOPATH/src/github.com/cossacklabs/acra/configs/acraproxy.conf

If you want, you can generate an example config yourself. Use: 

    $GOPATH/bin/acraproxy --dumpflags > acraproxy.conf

And run:

    $GOPATH/bin/acraproxy --config=acraproxy.conf

These instructions should be enough to get you up and running with AcraProxy, and you can proceed to the actual integration of Acra into a Django web app. For more advanced ways of setting up and launching AcraProxy, you can visit our dedicated [GitHub Wiki page](https://github.com/cossacklabs/acra/wiki/AcraProxy-and-AcraWriter).

## Integration

### Step 7. Integrating Acra with Django
Since in our example we’ll be integrating Acra into DjangoProject to protect blog posts, you need to clone DjangoProject’s repository (to the same machine/container that is running AcraProxy) with:

    git clone https://github.com/django/djangoproject.com.git

AcraWriter comes into play next. It is basically [Themis](https://www.github.com/cossacklabs/themis) that is generating AcraStructs with keys you've made available to AcraWriter. You can encrypt sensitive data by generating AcraStructs with AcraWriter anywhere in your app. AcraWriter can be used whenever you need to encrypt sensitive records. Install AcraWriter:

    pip install acrawriter

AcraWriter should have AcraServer's public key. This is necessary for encryption of AcraStructs in such a way that would only be read by AcraServer.

And AcraServer’s public key(s) to the public storage keys need to be given to AcraWriter. This is used for decryption of AcraStructs that AcraWriter has produced.
Put `.acrakeys/yourID_storage.pub` into any folder where your AcraWriter's function can access it.

To continue with the correct key distribution for our purposes, you need to save AcraServer’s public key to settings as `ACRA_SERVER_PUBLIC_KEY` through executing the following:

```
# djangoproject/settings/common.py
import json
import os
from pathlib import Path
from base64 import b64decode
.
.
.
ACRA_SERVER_PUBLIC_KEY = b64decode(SECRETS.get('acra_server_public_key'))
```

This AcraServer public key needs to be copied and pasted into a conf/secrets.json created for this purpose in a form of a base64 string:

```
{
    . . .
    "acra_server_public_key": "VUVDMgAAAC1w3M1uArNP+AWNhmOi6+bR6SXadlPbAh3XFnBuOnLziPeHn70T"
    . . .
}

```

Next, use model fields from acrawriter.django module:

```
# blog/models.py
. . .
import acrawriter.django
. . .

class Entry(models.Model):
    . . .
    headline = acrawriter.django.CharField(max_length=200)
    summary = acrawriter.django.TextField()
    summary_html = acrawriter.django.TextField()
    body = acrawriter.django.TextField()
    body_html = acrawriter.django.TextField()
    author = acrawriter.django.CharField(max_length=100)
    . . .

```

Continued:

```
# members/models.py
. . .
import acrawriter.django
. . . 
 
 
class IndividualMember(models.Model):
    email = acrawriter.django.EmailField(unique=True)
    contact_email = acrawriter.django.EmailField()
    billing_email = acrawriter.django.EmailField(blank=True, help_text='If different from contact email.',)
    . . .
```

Run migrations to bring it all together:

    python manage.py makemigrations
    python manage.py migrate

If you’ve been successful with implementing all the previous steps, your Django app should now be connecting to your local AcraProxy. To proceed with integration, run AcraProxy on port 5432 and now change db_host/trac_db_host in your conf/secrets.conf to 127.0.0.1 like this:

```

{ 
  "secret_key": "xyz",
  "db_host": "127.0.0.1",
  "trac_db_host": "127.0.0.1",
  "acra_server_public_key": "VUVDMgAAAC1w3M1uArNP+AWNhmOi6+bR6SXadlPbAh3XFnBuOnLziPeHn70T"
}
```

The final step in the process of integration Acra with Djangoproject is adding AcraWriter to requirements/common.txt:

```
. . .
stripe==1.43.0
Sphinx==1.4.9
acrawriter==1.0.0
```

This completes the process of integrating a fully operational Acra into your Django web app in a real-life setup that uses different machines/users. 

## Result
To test your Acra setup:


- Connect AcraProxy to AcraServer, send a regular request to your database through AcraProxy. If you see the answer, AcraProxy and AcraWriter are able to connect and forward signals back and forth. It means that the network and the keys are fine.


- Upon integrating AcraWriter into your code, try generating an AcraStruct from some payload. If you succeed in running AcraWriter code, Themis library is installed properly and the keys are located in the expected places.


- Write a row with AcraStruct into the database, either directly or through AcraProxy. Request this row through Acraproxy. If you see the decrypted payload in the response, the scheme works properly.

To test the work of Acra on your DjangoProject web app, launch it locally, and go to 127.0.0.1:8000/admin/. Add a new `Entry` post or a new `IndividualMember` and make sure that everything is displayed correctly in the list of objects. Then connect to the database and see for yourself that the data from the table has turned into unintelligible encrypted text - use:

    psql -h127.0.0.1 -p 5432 -U postgres --dbname=djangoproject -c "select * from blog_entries;"

>Note: AcraProxy must listen on 5432.

If the database returns all the data it contains in encrypted form, everything is working properly and you’ve successfully integrated Acra into your Django app!

## If You Want to Try Acra in Containers First
We’ve made some special effort to make Acra work with Docker. However, please remember that using Acra with containers is violating its basic security guarantee. Docker is immutable, and zones/keys are not. This means you might want to attach some storage and end up leaving keys accessible to attackers. So use Acra with Docker for testing purposes only. 

To simply test the waters of using Acra, you can use pre-made config files and examples below - they can also serve as a reference for integrating Acra with a Django app. 

In these examples, we generate the keys via:

    go run cmd/acra_genkeys/acra_genkeys.go

and then these keys are copied to AcraServer and AcraProxy containers.

Additionally, AcraProxy deletes all the keys that are no longer needed (i.e. private keys that should only be stored on the AcraServer's side). After that, all the keys should only be stored on the AcraServer's side because only AcraServer should access and manipulate these keys. No one should have access to the private keys of AcraServer as they are the keystone of the whole trust model.
 
You’ll need to download Acra, just like it was described above:

    git clone https://github.com/cossacklabs/acra
    cd acra

Generate the keys:

    go run cmd/acra_genkeys/acra_genkeys.go

And start AcraServer, Acraproxy, and PostgreSQL in separate Docker containers:

    docker-compose -f docker/docker-compose.pgsql-nossl-server-ssession-proxy.yml up -d

- `-f`  use specified docker-compose.yml file
- `-d`  run in background

After executing this command, you will have a running PostgreSQL with `postgres:postgres` `user:password` with forwarded 5432 port, AcraServer with keys that you generated above, and AcraProxy that forwards port 9494.

> Don’t forget to stop your local PostgreSQL if you run it before launching the Docker with PostgreSQL in a container or you’ll get an error from 2 instances of an application trying to listen on the same port.

By default, Docker will create 3 containers with the following names: `docker_acraserver_1`, `docker_acraproxy_1`, and `docker_pg_1`.

Install the example application dependencies:

```
virtualenv --python3=python acra_env
source acra_env/bin/activate
pip install -r examples/python/requirements.txt 
```
Create a database:

    echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres

You’ll be asked to input the password for PostgreSQL (`postgres`) and you’re ready to proceed.

### Using Acra in Docker Without Implementing Zones:
Let’s print  the contents of the database: 

    python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print

You should see nothing because there is no data in the database. But let’s add something:

```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"

python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data2"
```

And let’s try printing now:

```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

You will see an unreadable mishmash of numbers and letters - something like this: 

    b'""""""""UEC2\x00\x00\x00-d\x18e\xbc\x03.\x9fi\xecc\xbb\xfe\xa0...   

To make sure that the data is really encrypted, you can connect directly to the database and make pure select in the PostgreSQL terminal:

     echo "select * from test_example_without_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra

Now the data is encrypted and you know it. Let's read the data through AcraProxy by specifying port 9494 instead of 5432:

    python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print

You will see the decrypted data via Acra in the `data` column, i.e. `b'data1'`. Acra is working!

### Using Acra in Docker with Zones:
Shut down the previous active Docker containers before proceeding with this method! Use:

    docker-compose -f docker/docker-compose.pgsql-nossl-server-ssession-proxy.yml down

Use this .yml file to start AcraServer that supports Zones:
  
    docker-compose -f docker/docker-compose-with-zones.yml up -d

This command is similar to the command used for starting AcraServer without the support of Zones, but now AcraServer will also forward port 9191, which should be used for requests to HTTP API (adding Zones).

Create the database:     
    `echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres`

Print the data contained in the database:

    python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print

Just like in the example above (using Docker with Acra without Zones), the command should print nothing, but let’s now add some data by running a Python script `example_with_zone.py` for that:

    python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"

The script will print:

```
data: data1
zone: DDDDDDDDmufclpqHJfnTDJZW
saved with zone: DDDDDDDDmufclpqHJfnTDJZW
```

It made a request to HTTP API of AcraServer through AcraProxy to add a new Zone and used the response (Zone ID and Zone public key) for encrypting the data. `zone: DDDDDDDDmufclpqHJfnTDJZW` is the Zone ID that should be used for fetching decrypted data via AcraServer.

If we print the data now, we will see something like this:

```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
id  - zone - data -   raw_data
92075 - b'without zone' - b'""""""""UEC2\x00\x00\x00-E\xf90\x93\x031]\xb8\xd9\x04\xf3\xc1R\x95U1sd\xcd\xe6\xca\xef4\x14K.\xd3\xa7\xbb\x8d\x80\x18\x84v4o\x1d \'\x04&T\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00 \x00\x00\x00Ri\xf0,\x91\xe8\xb3Y\x861\xaend\x10\x89t\xe3\xa6\x8e\xe3\xbf8+."\x17\xd2s\xd3\xc4m\xa5\xbf+\xce\x85G9\xca\x15\x01X\xd3\x87;$2\xed\xd5\xca7\xec!\x07\xcb\xee\xd9\xd7\xd8Y1\x00\x00\x00\x00\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00\x05\x00\x00\x00\x9f\xd0\x1f\x7fkZ\xaah\xb9\xe2s\x15\xwj2\x0b[o\r\x01\xcf\xacC\xdbt\x86\xae\xd4\xb2\xb8' - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```

Here `b'without zone'` is a hardcoded string in example script for demonstrating usage without Zones.

Now let’s try to print what’s happening on port 9494 (used by AcraProxy):

    python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print

Nothing will happen because now AcraServer fails to match Zone ID and it doesn’t decrypt the data. All the logging happens on AcraServer only. This needs to be done to make sure that attackers are unable to figure out what exactly is wrong with their attempts at performing decryption. 

With a correct Zone ID and AcraProxy listening on port 9494 everything will work correctly (use your own Zone ID, it must be different from the one provided in the example below):

    python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDmufclpqHJfnTDJZW

Now we’ll be able to see the decrypted data:

```
use zone_id:  DDDDDDDDmufclpqHJfnTDJZW
id  - zone - data -   raw_data
92075 - b'DDDDDDDDmufclpqHJfnTDJZW' - data1 - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```

Let’s see how the data is stored in the database:

    echo "select * from test_example_with_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra

And if we try to print the data with incorrect Zone ID through AcraProxy, we’ll see that AcraServer didn’t decrypt it and passed the data as is:

    python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDINCORRECTZONEIDW

Congratulations! Acra is now working with Zones! 

## Conclusion
As you can see, establishing cryptographic protection for the data in your web app with Acra is a very straightforward and simple process. We hope that this tutorial was fun and informative and that you will be using Acra in the future.  If you only tried the Docker-based examples, try running Acra in a real-world setup - it’s just as convenient.








    




