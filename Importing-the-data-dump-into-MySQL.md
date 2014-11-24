### Installing MySQL for OSX

```bash
brew install mysql

// staring MySQL
mysql.server start
```

GUI Tool [SequelPro](http://www.sequelpro.com/)
```bash
brew cask install sequel-pro
```

### Creating the DB schema & importing

1. Login to 127.0.0.1 (not `localhost`) with the default user `root` (no password)
2. Create DB `stackoverflow` and set up DB Schema and import SQL with this script: https://gist.github.com/gousiosg/7600626
```bash
msyql -u root -h 127.0.0.1
```
4. Run Ruby script from link above to unescape some XML strings.
```bash
ruby ./unescape.rb
```

### MySQL CLI
Just some useful commands when working with MySQL.

```sql
SHOW DATABASES;

USE {database};

DROP {database};

SHOW TABLES;
```
A good summary can be found [here](https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial).
### Cleaning the data 
TODO