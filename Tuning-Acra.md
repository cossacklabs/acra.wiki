Acra was built to not only provide optimal security model out of the box but also provide a number of ways to control (and sometimes programmatically reconfigure) some of security and performance properties. 

## Strategies for increased security

### Wholecell vs Injectedcell 

- `Injectedcell` (`--injectedcell` CLI parameter) can be used as [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity) instrument: you can hide AcraStruct in a large JPEG picture, and store it, thus increasing the complexity of locating sensitive data. 

### Zones

- If you have a lot of resources to run Acra on, or you've got not too many users, you can map each user to separate zone, this way making each user compartmented key-wise. 

## Strategies for increased performance

### Some performance metrics

During feature freeze of [0.7.5](https://github.com/cossacklabs/acra/releases/tag/0.75) and when we were [researching insane memory leaks](https://www.cossacklabs.com/blog/investigating-go-memory-leaks.html), we did a few performance tests to understand how much performance penalty will Acra impose on full roundtrip to app and back. We wrote 10k rows, requested 10k requests:

|-|read|write|
|---|---|---|
|without acra|6.263646909 sec|36.397444647 sec|
|without zone, no encrypted records|21.764239688 sec|-|
|without zone, all encrypted records|34.915005008 sec|70.29645783|
|with zone, no encrypted records|22.799269264 sec|-|
|with zone, all encrypted records|37.159501001 sec| 74.951257645 sec|

The goal was to never exceed 10x performance penalty (typical for using intepreted languages with random-quality libraries and poor concurrency). Writes are 2x slower, reads are 6 times slower max. It is worth mentioning that compiling [Themis](https://www.github.com/cossacklabs/themis), while changing [underlying cryptography backend](https://github.com/cossacklabs/themis/wiki/Cryptographic-donors) to some more robust implementations of crypto primitives, can significantly improve Acra performance.

### Wholecell vs Injectedcell

- Performance-wise, `wholecell` is much faster than `injectedcell`, because it does not require scanning whole byte stream. 
- If you're using `injectedcell` mode, you might want to limit the length of your database response - the longer it is, the longer it scans for AcraStruct. 

### Zones

- The more zones and zone keys you've got, the longer it takes to scan through database response. 