# SimpleAuth

### YML
To convert from YML, you put the folder with files in the folder called convert at plugins/PiggyAuth. Then you do /convert simpleauth yml <directory>.

### SQLite3
To convert from SQLite3, you put the database file in the folder called convert at plugins/PiggyAuth. Then you do /convert simpleauth sqlite3 <file> <table>. The default file name is players.db and the default table name is players.

### MySQL
To convert from MySQL, you put the database file in the folder called convert at plugins/PiggyAuth. Then you do /convert simpleauth mysql <db> <host> <user> <password> <name> <port> <table>. The default table name is simpleauth_players.

