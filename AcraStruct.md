**Acrastruct = BEGIN_TAG + PUBLIC_KEY + ENCRYPTED_RANDOM_KEY + DATA_LENGTH + ENCRYPTED_DATA**

- BEGIN_TAG[3] - 3 bytes, header mark (can be changed)
- PUBLIC_KEY[45] - Generated Temp_Writer_Public
- ENCRYPTED_RANDOM_KEY[84] - SMessage(temp_writer_private, acra_public)-encrypted RK (see next) 
- DATA_LENGTH[8] - Length of Encrypted data (see next)
- ENCRYPTED_DATA[DATA_LENGTH] - payload, encrypted with Random key RK