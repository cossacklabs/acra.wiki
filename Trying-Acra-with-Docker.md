# Acra vs Docker

Reading through the docs, what about my precious beloved containers, you might ask? The answer is **here they are**- it works with Docker, we've put some effort to help you run Acra within Docker, yet we do not advise to do this in production environments. 

This is why this document is called Trying Acra with Docker, not Using Acra with Docker in production. 

## Precautions

**Storing keys safeuly is problematic**. Why is that? Because Docker is immutable, and zones/keys are not. Which means you might want to attach some storage and end up keeping keys accessible to attackers. There are multiple ways to solve this problem, and we will address it in future releases in a convenient, yet secure fashion. Just not yet.

## Using Acra in Docker

This example relies on pre-made config files and pre-made examples. They're rather simple, and posess no magic: you can use them as reference when integrating Acra into your application.

### Download Acra
```
git clone https://github.com/cossacklabs/acra
cd acra
```

### Generate keys
```
go run cmd/acra_genkeys/acra_genkeys.go
```

### Start Acraserver, Acraproxy, Postgresql

... in separate Docker containers. 

```
docker-compose -f docker/docker-compose.yml up -d
```

* `-f` use specified docker-compose.yml file
* `-d` run in background

After running this command, you will have running postgresql with `postgres:postgres` user:password with forwarded 5432 port, acraserver with keys that you generated above and acraproxy which forward port 9494

By default, Docker will create 3 containers with next names: `docker_acraserver_1`, `docker_acraproxy_1` and `docker_pg_1`

### Install example application dependencies
```
python3 -m venv acra_env
source acra_env/bin/activate
cd wrappers/python
python setup.py install
cd -
pip install -r examples/python/requirements.txt
```

### Create database
```
echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres
```

### Usage without zones

**Print data in db**
```
python examples/python/save_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

You should see nothing.

**Let's add some data!**

```
python examples/python/save_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"
python examples/python/save_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data2"
```

And print now:

```
python examples/python/save_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

You will see some unreadable data like `b'""""""""UEC2\x00\x00\x00-d\x18e\xbc\x03.\x9fi\xecc\xbb\xfe\xa0...`

To be sure that data is really encrypted, you can connect to db directly and make pure `select`
in psql terminal:
```
echo "select * from test_example_without_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra
```

It's encrypted data. Let's read data through acraproxy by **specifying port 9494 instead 5432**

```
python examples/python/save_without_zone.py --public_key=.acrakeys/client_storage.pub --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print
```

Now you will see decrypted data via Acra in `data` column like `b'data1'`

### Using Acra in Docker with zones

**WARNING**: Before executing shutdown previous containers `docker-compose -f docker/docker-compose.yml down`

To running AcraServer with zone support we should use another .yml file:

```
docker-compose -f docker/docker-compose-with-zones.yml up -d
```

This command does the same as above, but AcraProxy will forward one more port: 9191. This port should be used for requests to http api (adding [zones](Zones))

**Create database**

```
echo "create database acra with encoding utf8;" | psql -h 127.0.0.1 -p 5432 -U postgres
```

**Print data in db**
```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```

Should be nothing

**Let's now add some data**

Let's run a python script `save_with_zone.py` for that:

```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --data="data1"
```

This script will print:

```
data: data1
zone: DDDDDDDDmufclpqHJfnTDJZW
saved with zone: DDDDDDDDmufclpqHJfnTDJZW
```

This script made request to http api of Acraserver through Acraproxy to add a new zone and used response (zone id and zone public key) for encrypting data. `zone: DDDDDDDDmufclpqHJfnTDJZW` is zone id that should used for [fetching decrypted data](AcraProxy-and-AcraWriter#reading) via Acraserver.

**Let's print the data now**
```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=5432 --print
```
We should see something like:
```
id  - zone - data -   raw_data
92075 - b'without zone' - b'""""""""UEC2\x00\x00\x00-E\xf90\x93\x031]\xb8\xd9\x04\xf3\xc1R\x95U1sd\xcd\xe6\xca\xef4\x14K.\xd3\xa7\xbb\x8d\x80\x18\x84v4o\x1d \'\x04&T\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00 \x00\x00\x00Ri\xf0,\x91\xe8\xb3Y\x861\xaend\x10\x89t\xe3\xa6\x8e\xe3\xbf8+."\x17\xd2s\xd3\xc4m\xa5\xbf+\xce\x85G9\xca\x15\x01X\xd3\x87;$2\xed\xd5\xca7\xec!\x07\xcb\xee\xd9\xd7\xd8Y1\x00\x00\x00\x00\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00\x05\x00\x00\x00\x9f\xd0\x1f\x7fkZ\xaah\xb9\xe2s\x15!#wj2(\x0b[o\r\x01\xcf\xacC\xdbt\x86\xae\xd4\xb2\xb8' - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```
Here `b'without zone'` is hardcoded string in example script for demonstrating usage without zones. 

**Let's try print using Acraproxy port 9494**
```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print
```
We will see the same because Acraserver can't match zone id and decrypt data. The only logging that happens now happens on AcraServer to make sure that attackers will not be able to figure out what in their attempts fails the decryption.

**Let's try print using Acraproxy port 9494 and pass correct zone id**
```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDmufclpqHJfnTDJZW
```
*Note: use your generated zone id here, it should be different than one in example*

Now we can see decrypted data:
```
use zone_id:  DDDDDDDDmufclpqHJfnTDJZW
id  - zone - data -   raw_data
92075 - b'DDDDDDDDmufclpqHJfnTDJZW' - data1 - (zone: DDDDDDDDmufclpqHJfnTDJZW) - data1
```

Let's see how data is stored in db:
```
echo "select * from test_example_with_zone" | psql -h127.0.0.1 -p5432 -Upostgres acra
```

Now let's try print data with incorrect zone id through Acraproxy:
```
python examples/python/save_with_zone.py --db_user=postgres --db_password=postgres --host=127.0.0.1 --port=9494 --print --zone_id=DDDDDDDDINCORRECTZONEIDW
```
You will see that Acraserver couldn't decrypt and passed the data as is.

## Important: key distribution

In this example we generated keys via `go run cmd/acra_genkeys/acra_genkeys.go` and then this keys was copied to Acraserver and Acraproxy containers. Additionaly Acraproxy deleted all unneeded keys (private keys that should 
store only Acraserver). After that all keys should be stored only on Acraserver side because only AcraServer should access and manipulate these keys. And no one should have access to private keys of Acraserver, they're the crown of jewels of the whole trust model.