## SimpleAuth

### YML
- Place your SimpleAuth files into the `convert` folder in `plugins/PiggyAuth`.
- Run `/convert simpleauth yml <directory>`. Example: `/convert simpleauth yml players/a/files`

### SQLite3
- Place your SimpleAuth database into the `convert` folder in `plugins/PiggyAuth`.
- Run `/convert simpleauth sqlite3 <file> <table>`. ex: `convert simpleauth sqlite3 simpleauth.db players` </br>
INFO: The default file name is `players.db` and the default table name is `players`. For this to work, make sure you have the sqlite3 extension installed.

### MySQL
- Run `/convert simpleauth mysql <host> <user> <password> <name> <port> <table>`. ex: `/convert simpleauth mysql localhost root mylegitpassword simpleauth 3306 players`</br>
INFO: The default table name created will is `simpleauth_players`. For this to work, make sure you have the mysql extension installed.

## ServerAuth

### YML
- Place your ServerAuth files into the `convert` folder in `plugins/PiggyAuth`.
- Then you do `/convert serverauth yml <directory> <algorithm>`. ex: `/convert serverauth yml players/a/files sha256`</br>
INFO: The default encryption algorithm is sha256

### MySQL
- Run `/convert serverauth mysql <host> <user> <password> <name> <port> <table> <algorithm>`. ex: `/convert serverauth mysql localhost root mylegitpassword serverauth 3306 players sha256`. </br>
INFO: The default table name is `simpleauth_players` The default encryption algorithm is sha256. For this to work, make sure you have the mysql extension installed.

