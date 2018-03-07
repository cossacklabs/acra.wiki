# Acra vs Docker

If you've been wondering if you can use containers with Acra, the answer is yes you can. Acra works with [Docker](https://www.docker.com/what-docker) as we've put some effort into helping you run Acra within Docker. However, we advise only doing this for testing purposes, and NOT in real-world production environments. 

This is why this document is called "Trying Acra with Docker", not "Using Acra with Docker in Production". 

## Precautions

**It is problematic to store the keys safely**. Why is that so? Because Docker is immutable and Zones/keys are not. This means you might want to attach some storage and end up making the keys accessible to attackers. There are multiple ways to solve this problem, and we will address it in the future releases in a convenient and secure fashion. 

## Using Acra in Docker

This example relies on pre-made config files and pre-made examples. They're rather simple and you can use them as a reference point when integrating Acra into your own application.

### Download Acra
```
git clone https://github.com/cossacklabs/acra
cd acra
```

### Generate keys
```
go run cmd/acra_genkeys/acra_genkeys.go
```

### Start AcraServer, AcraProxy, PostgreSQL

Start AcraServer, AcraProxy, and PostgreSQL in separate Docker containers. 

```
docker-compose -f docker/docker-compose.yml up -d
```

* `-f` use a specified docker-compose.yml file
* `-d` run in background

After executing this command, you will have a running PostgreSQL with `postgres:postgres` user:password with forwarded 5432 port, AcraServer with keys that you generated above, and AcraProxy that forwards port 9494.

By default, Docker will create 3 containers with the following names: `docker_acraserver_1`, `docker_acraproxy_1`, and `docker_pg_1`

### Install the dependencies for the example application:
```
python3 -m venv acra_env
source acra_env/bin/activate
cd wrappers/python
python setup.py install
cd -
pip install -r examples/python/requirements.txt
```

### Create a database:
```
echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres
```

### To Use Acra without Zones:

**Print data in the database**
```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

You should see nothing.

**But let's add some data now!**

```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data2"
```

We've added data, let's print it:

```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

You will see some incomrehensible string of character, something like `b'""""""""UEC2\x00\x00\x00-d\x18e\xbc\x03.\x9fi\xecc\xbb\xfe\xa0...`. This is what the data looks like in an encrypted form.

To make sure that the data is really encrypted, you can connect to the database directly and make a pure `select`
in the psql terminal:
```
echo "select * from test_example_without_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra
```

Now it is encrypted data. Let's read the data through AcraProxy by specifying port 9494 instead of 5432:

```
python examples/python/example_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print
```

Now you will see the decrypted data via Acra in the `data` column, i.e. `b'data1'`.

### Using Acra in Docker with Zones

**WARNING**: Shutdown previous containers first! Use: `docker-compose -f docker/docker-compose.yml down`

To start AcraServer with support of Zones, we should use another .yml file:

```
docker-compose -f docker/docker-compose-with-zones.yml up -d
```

This command does the same thing as the command above, but AcraProxy will forward one more port: 9191. This port should be used for requests to HTTP API (adding [Zones](Zones)).

**Create database**

```
echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres
```

**Print data in db**:
```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

Nothing should be printed. But let's add some data now using a Python script `example_with_zone.py`:

```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"
```

The script will print:

```
data: data1
zone: DDDDDDDDmufclpqHJfnTDJZW
saved with zone: DDDDDDDDmufclpqHJfnTDJZW
```

This script made a request to HTTP API of AcraServer through AcraProxy to add a new Zone and used response (Zone ID and Zone public key) for encrypting the data. `zone: DDDDDDDDmufclpqHJfnTDJZW` is the Zone ID that should be used for [fetching the decrypted data](AcraProxy-and-AcraWriter#reading) via AcraServer.

**Let's print the data now:**
```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```
We should see something like:
```
id  - zone - data -   raw_data
92075 - b'without zone' - b'""""""""UEC2\x00\x00\x00-E\xf90\x93\x031]\xb8\xd9\x04\xf3\xc1R\x95U1sd\xcd\xe6\xca\xef4\x14K.\xd3\xa7\xbb\x8d\x80\x18\x84v4o\x1d \'\x04&T\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00 \x00\x00\x00Ri\xf0,\x91\xe8\xb3Y\x861\xaend\x10\x89t\xe3\xa6\x8e\xe3\xbf8+."\x17\xd2s\xd3\xc4m\xa5\xbf+\xce\x85G9\xca\x15\x01X\xd3\x87;$2\xed\xd5\xca7\xec!\x07\xcb\xee\xd9\xd7\xd8Y1\x00\x00\x00\x00\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00\x05\x00\x00\x00\x9f\xd0\x1f\x7fkZ\xaah\xb9\xe2s\x15!#wj2(\x0b[o\r\x01\xcf\xacC\xdbt\x86\xae\xd4\xb2\xb8' - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```
Here `b'without zone'` is a hardcoded string in example script for demonstrating the usage without Zones. 

**Let's try to print what's going on with AcraProxy on port 9494**:
```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print
```
We will see that nothing happened because AcraServer now fails to match Zone ID and so it doesn't decrypt the data. The only logging that happens now happens on AcraServer. This needs to be done to make sure that the attackers are not able to figure out what exactly is wrong with their attempts to perform decryption.

**Let's try print for using AcraProxy port 9494 and passing the correct Zone ID**
```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDmufclpqHJfnTDJZW
```
*Note: Use your own generated Zone ID here, it should be different from the one in the example*

Now we can see the decrypted data:
```
use zone_id:  DDDDDDDDmufclpqHJfnTDJZW
id  - zone - data -   raw_data
92075 - b'DDDDDDDDmufclpqHJfnTDJZW' - data1 - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```

Let's see how the data is stored in the database:
```
echo "select * from test_example_with_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra
```

Now let's try print for the data with incorrect Zone ID through AcraProxy:
```
python examples/python/example_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDINCORRECTZONEIDW
```
You will see that AcraServer couldn't decrypt and passed the data as is.

## Important note on key distribution

In this example, we generated the keys via `go run cmd/acra_genkeys/acra_genkeys.go`, and then these keys were copied to AcraServer and AcraProxy containers. Additionally, AcraProxy deleted all the no longer needed keys (private keys that should only be stored on the AcraServer's side). After that, all the keys should only be stored on the AcraServer's side because only AcraServer should be able to access and manipulate these keys. No one should have access to the private keys of AcraServer as they are the keystone of the whole trust model.