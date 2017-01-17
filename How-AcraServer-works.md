- Upon first AcraProxy connection, AcraServer does not connect to database and 
sits in wait mode.
- When first AcraProxy connection arrives, AcraServer initializes Secure Session. 
During initialization, AcraProxy sends it's id within Secure Session protocol, 
whereas AcraServer tries to find public key `<id>.pub` and private key `<id>_server` 
which should be in `.acrakeys` or wherever `keys_dir` parameter points to. If
 such keys are found, AcraServer is able to establish the connection. 
- After successful session initialization, AcraServer creates database connection
 via `--db_host`/`--db_port` parameters and starts forwarding all requests coming 
 from AcraProxy into the database. Upon receiving the answer, AcraServer attempts
  to decrypt Zone_id and AcraStruct. If zones are disabled, stream gets parsed 
  for only AcraStruct. If AcraStruct was not detected, database response will be 
  passed as is.
- If AcraStruct was recognized (with or without zone), AcraServer will attempt 
unpacking AcraStruct and decrypt payload. After that, AcraServer will replace 
the AcraStruct with decrypted payload, change packet length and return the answer
 to application via AcraProxy. Acra allows users to combine several zones and 
 zone-dependent AcraStructs in one query - the only rule is that each AcraStruct 
 will be attempted to decrypt with zone key, that corresponds to latest preceeding
  matched zone_id. 
- If AcraServer detects Poison record within AcraStruct decryption stream, 
depending on parametetrs, AcraServer will either shut down decryption, run alarm 
script, or do both. 
- Loop, repeat