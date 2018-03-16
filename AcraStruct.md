## AcraStruct container format

```AcraStruct = BEGIN_TAG + PUBLIC_KEY + ENCRYPTED_RANDOM_KEY + DATA_LENGTH + ENCRYPTED_DATA```

- BEGIN_TAG[8] — 8 bytes, header tag (can be changed);
- PUBLIC_KEY[45] — generated Temp_Writer_Public;
- ENCRYPTED_RANDOM_KEY[84] — SMessage(temp_writer_private, acra_public)-encrypted RK (see next); 
- DATA_LENGTH[8] — length of the Encrypted data (see next);
- ENCRYPTED_DATA[DATA_LENGTH] — payload encrypted with Random key RK.

## AcraStruct generation algorithm

- Generate Temporary Writer keypair with EC keys in Themis. 
- Generate random symmetric key RK, 32 bytes long.
- Encrypt RK with [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) (acra_public, temp_writer_private).
- Encrypt the payload with [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) in Seal mode.
- Erase/fill with 0s memory area with the RK. 
- Measure the payload and transform it to little endian 8 bytes long.
- Connect them together as described in the original formula.
- You're done! 

## Zone IDs

Although not directly related to AcraStructs, Zone IDs are used for matching Zones to keys. Current format is 8 bytes "begin tag" + 16 symbols a-zA-Z. 