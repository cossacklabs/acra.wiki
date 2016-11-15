# What is Acra

Acra is a transparent encryption daemon, built with certain special features:
- several layers of access compartmentation to secrets to enforce better security and detect malicious behavior early.
- special architecture, which enforces high level of usability for developers and security for the data their apps accumulate.

One of the key design goals was to ensure that engineering behind security guarantees is compatible with modern software development practices: 
- with typical division between application and database
- with arbitrary number of application hosts, consumer microservices and database nodes
- high level of abstraction in database consumption patterns in app code. 

Acra работает в связке app + ssproxy + acra + postgresql. 
Суть в том, что бы данные шифровались на клиенте и дальше передавались лишь в шифрованном виде к базе, используя для этого ключи acra и случайно сгенерированные временные ключи на клиенте. После шифрования и записи в бд данные может расшифровать только акра. Ни бд, ни приложение. В случае если украдут базу, данные останутся зашифрованы. Если прикинутся вашим приложением, то ваши данные злоумышленники не получат. Ваши данные будут расшифрованы лишь в случае компрометации сервера приложения, кражи ключей и использования ssproxy, в случае когда акра работает без использования зон, либо в случае компрометации сервера приложения, кражи ключей, использования ssproxy, получения всех идентификаторов зон и правильном запросе в бд через акру, либо компрометации акры и вашей бд одновременно.
