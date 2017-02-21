Acra was built to not only provide optimal security model out of the box but also provide a number of ways to control (and sometimes programmatically reconfigure) some of security and performance properties. 

## Strategies for increased security

### Wholecell vs Injectedcell 

- `Injectedcell` (`--injectedcell` CLI parameter) can be used as [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity) instrument: you can hide AcraStruct in a large JPEG picture, and store it, thus increasing the complexity of locating sensitive data. 

### Zones

- If you have a lot of resources to run Acra on, or you've got not too many users, you can map each user to separate zone, this way making each user compartmented key-wise. 

## Strategies for increased performance

### Wholecell vs Injectedcell

- Performance-wise, `wholecell` is much faster than `injectedcell`, because it does not require scanning whole byte stream. 
- If you're using `injectedcell` mode, you might want to limit the length of your database response - the longer it is, the longer it scans for AcraStruct. 

### Zones

- The more zones and zone keys you've got, the longer it takes to scan through database response. 