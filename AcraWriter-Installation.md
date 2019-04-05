| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: Building AcraWriter for your language](https://docs.cossacklabs.com/pages/documentation-acra/#building-acrawriter-for-your-language) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Installing AcraWriter — Building AcraWriter for your language

Acra uses [Themis](https://www.github.com/cossacklabs/themis) for performing cryptographic computations. AcraWriter is basically Themis + high-level code that generates [AcraStructs](https://github.com/cossacklabs/acra/wiki/AcraStruct) from the input data and public key.

There are many languages / architectures supported by Themis and most of them will eventually be supported by Acra, too. 

# Installation steps common for most of available languages

## Install dependencies

```bash
sudo apt install git libssl-dev make build-essential
```

## Install [Themis](https://www.github.com/cossacklabs/themis) 

```bash
git clone https://github.com/cossacklabs/themis.git
cd themis
make
sudo make install
cd -
```

## Get Acra sources
```bash
git clone https://github.com/cossacklabs/acra.git
cd acra
```

# Python

## Installation

```bash
sudo apt install python-pip
pip install acrawriter
```

## Testing

```python
from pythemis.skeygen import GenerateKeyPair, KEY_PAIR_TYPE
from acrawriter import create_acrastruct

keypair = GenerateKeyPair(KEY_PAIR_TYPE.EC)
create_acrastruct(b'some data', keypair.export_public_key())
```
Output
```
'""""""""UEC2\x00\x00\x00-\xc2\xda\xbc\x03\x03`/\xc5\x8d.|DuX\xc4\x1c\xe5\x11\xd2>.\xc7.\xf3\xe5\xa5\xec\x83\xdbC\xd9\xdb/\x85K\x19\xe5 \'\x04&T\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00 \x00\x00\x00\xb1o\xde\xbf\xcc\xa1\xe6\x13\x00MT)\x98\x95@Z?\xd1\xea\xa2n\xa1\xf7\x93\x9dD\xf4Gr\n?8J\x94\x1c$\x86\x91\xdc\x05^\x1d\xe0>\x18ru\xa4A\x04\xf9\x98X]\x13\x9c$\x97~\x145\x00\x00\x00\x00\x00\x00\x00\x00\x01\x01@\x0c\x00\x00\x00\x10\x00\x00\x00\t\x00\x00\x00D\xe7\xafw\x82\xb3\xff"q3\x94\x17X\x14+\xe6e\x07\xecR>\xc9\x9d\xd4\xa8"T\xf5(\xcf:\x83\xe8\x82\x02\xcf\x16'
```

## Examples
[With zones](https://github.com/cossacklabs/acra/blob/master/examples/python/example_with_zone.py) and [without zones](https://github.com/cossacklabs/acra/blob/master/examples/python/example_without_zone.py)

# Ruby

## Installation

```bash
gem install acrawriter
```
## Test
```bash
gem install --user-install minitest rake
rake test
```
Output
```
...

# Running:

.

Finished in 0.003829s, 261.1501 runs/s, 0.0000 assertions/s.

1 runs, 0 assertions, 0 failures, 0 errors, 0 skips
```

## Examples
[With zones](https://github.com/cossacklabs/acra/blob/master/examples/ruby/example_with_zone.rb) and [without zones](https://github.com/cossacklabs/acra/blob/master/examples/ruby/example.rb)

# Nodejs
> IMPORTANT: Before proceeding, you need to [install the dependencies and Themis](https://github.com/cossacklabs/acra/wiki/AcraWriter-installation#installation-steps-common-for-all-the-available-languages).

## Installation
```bash
sudo apt install node npm
sudo apt install nodejs-legacy
sudo npm install -g npm
cd wrappers/nodejs
npm install nan
npm install
```
## Test
```
node test.js
```
Output
```
work
```
## Examples
[With zones](https://github.com/cossacklabs/acra/blob/master/examples/nodejs/examples_with_zone.js) and [without zones](https://github.com/cossacklabs/acra/blob/master/examples/nodejs/examples_without_zones.js)

# PHP

> IMPORTANT: Before proceeding, you need to [install the dependencies and Themis](https://github.com/cossacklabs/acra/wiki/AcraWriter-installation#installation-steps-common-for-all-the-available-languages).

## Installation
```bash
sudo apt install php5 php5-dev
cd themis
sudo make phpthemis_install
# extension=phpthemis.so
sudo nano /etc/php5/cli/php.ini
# check that extension is available
php --ri phpthemis
cd -
```
## Test
```bash
php acra/wrappers/php/test.php
```
Output 
```
work
```
Now use `acra/wrappers/php/acrawriter.php` in your project. In future 
`acrawriter` will contain composer.json and will be added to packagist.

## Examples
[With Zones](https://github.com/cossacklabs/acra/blob/master/examples/php/example_with_zone.php) and [without Zones](https://github.com/cossacklabs/acra/blob/master/examples/php/example.php)

# Golang

> IMPORTANT: Before proceeding, you need to [install the dependencies and Themis](https://github.com/cossacklabs/acra/wiki/AcraWriter-installation#installation-steps-common-for-all-the-available-languages).

## Installation
```bash
sudo apt install golang
# leave your GOPATH or set some
export GOPATH=$HOME/work
go get github.com/cossacklabs/acra/acra-writer
```

## Test
```
go test github.com/cossacklabs/acra/acra-writer
```
Output
```
ok  	github.com/cossacklabs/acra/acra-writer	0.112s
```

## Examples
[With Zones](https://github.com/cossacklabs/acra/blob/master/examples/golang/src/example_with_zone/example_with_zone.go) and [without Zones](https://github.com/cossacklabs/acra/blob/master/examples/golang/src/example/example.go).


# iOS

## Installation via CocoaPods

Update your Podfile with

```bash
pod 'acrawriter'
```

## Examples and tests

See iOS project example in [examples/objc](https://github.com/cossacklabs/acra/tree/master/examples/objc) for generating AcraStruct with and without Zones, and decrypting them using AcraTranslator via HTTP API.    

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|