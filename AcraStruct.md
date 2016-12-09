## AcraStruct container format

**AcraStruct = BEGIN_TAG + PUBLIC_KEY + ENCRYPTED_RANDOM_KEY + DATA_LENGTH + ENCRYPTED_DATA**

- BEGIN_TAG[8] - 8 bytes, header mark (can be changed)
- PUBLIC_KEY[45] - Generated Temp_Writer_Public
- ENCRYPTED_RANDOM_KEY[84] - SMessage(temp_writer_private, acra_public)-encrypted RK (see next) 
- DATA_LENGTH[8] - Length of Encrypted data (see next)
- ENCRYPTED_DATA[DATA_LENGTH] - payload, encrypted with Random key RK

## Algorithm to generate AcraStruct 

- Generate Temporary Writer keypair w/EC keys in Themis 
- Generate random symmetric key RK, 32 bytes long
- Encrypt RK with [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) (acra_public, temp_writer_private)
- Encrypt Payload with [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) in Seal mode
- Erase/fill with 0s memory area with RK 
- Measure payload and transform to little endian 8 bytes long
- Connect them together as prescribed in original formula
- You're done! 

> Note: BEGIN_TAG is 8 symbols, who of which are outside human-readable part of ascii table, to minimize collisions with other data user might possibly store in database. 

## Zone IDs

Although not directly related to AcraStructs, Zone IDs are used to match zones to keys. Current format is 8 bytes begin tag + 16 symbols a-zA-Z. 