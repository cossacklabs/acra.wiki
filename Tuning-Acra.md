Acra was built to not only provide optimal security model out of the box, but also provide a number of ways to control (and sometimes programmatically reconfigure) some of security and performance properties. 

## Strategies for increased security

### Wholecell vs Injectedcell 

- `Injectedcell` can be used as [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity) instrument: you can hide AcraStruct in a large JPEG picture, and store it, thus increasing complexity of locating sensitive data. 

## Strategies for increased performance

### Wholecell vs Injectedcell

- Performance-wise, `wholecell` is much faster than `injectedcell`, because it does not require scanning whole bytestream. 
- If you're using `injectedcell` mode, you might want to limit length of your database response - the longer it is, the longer it scans for AcraStruct. 

