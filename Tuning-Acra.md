| :warning: Attention! This documentation is for Acra v0.82.0. Please visit [Cossack Labs Documentation Server: Tuning Acra for additional features](https://docs.cossacklabs.com/pages/tuning-acra/) for the latest version of this documentation page.  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Acra is designed to provide optimal security model out of the box, as well as to provide a number of ways for controlling (and sometimes programmatically reconfiguring) some of the security and performance properties.

## Strategies for increased security

### WholeCell vs InjectedCell 

- `Injectedcell` (`--acrastruct_injectedcell_enable` CLI parameter) can be used as a means of [security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity): you can hide AcraStruct in a large JPEG picture, and store it, thus increasing the complexity of locating the sensitive data. 

### Zones

- If you have a lot of resources to run Acra on, or a small number of users, you can map each user to a separate zone. This will make each user compartmented key-wise. 

## Strategies for increased performance

### Some performance metrics

During the feature freeze of [0.75](https://github.com/cossacklabs/acra/releases/tag/0.75) and when we were [researching insane memory leaks](https://www.cossacklabs.com/blog/investigating-go-memory-leaks.html), we did a few performance tests to understand how much performance penalty Acra will impose on the full roundtrip to the app and back. We wrote 10k rows, requested 10k requests:

|-|read|write|
|---|---|---|
|without acra|6.263646909 sec|36.397444647 sec|
|without zone, no encrypted records|21.764239688 sec|-|
|without zone, all encrypted records|34.915005008 sec|70.29645783|
|with zone, no encrypted records|22.799269264 sec|-|
|with zone, all encrypted records|37.159501001 sec| 74.951257645 sec|

The goal was to never exceed the 10x performance penalty (typical for using interpreted languages with random quality libraries and poor concurrency). Writes could be 2x slower and reads — 6 times slower max. It is worth mentioning that compiling [Themis](https://www.github.com/cossacklabs/themis) while changing the [underlying cryptography backend](https://github.com/cossacklabs/themis/wiki/Cryptographic-donors) to some more robust implementations of crypto primitives can significantly improve Acra performance.

### WholeCell vs InjectedCell

- Performance-wise, `wholecell` is much faster than `injectedcell` because it doesn't require scanning the whole byte stream. 
- If you're using `injectedcell` mode, you might want to limit the length of your database response - the longer it is, the longer it scans for AcraStruct. 

### Zones

- The more Zones and Zone keys you've got, the longer it takes to scan through the database response.     

| :warning: Another reminder! This documentation is for Acra v0.82.0. For the latest documentation, example projects, tutorials, demos, and additional materials please visit [Cossack Labs Documentation Server](https://docs.cossacklabs.com/products/acra/).  :warning: |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|