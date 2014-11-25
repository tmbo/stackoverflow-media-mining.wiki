### Installing MySQL for OSX

```bash
brew install mysql

// starting MySQL
mysql.server start
```

GUI Tool [SequelPro](http://www.sequelpro.com/)
```bash
brew cask install sequel-pro
```

### Creating the DB schema & importing

1. Login to 127.0.0.1 (not `localhost`) with the default user `root` (no password)
2. Create DB `stackoverflow` and set up DB Schema and import SQL with this script: https://gist.github.com/hotzenklotz/20c423b1d8f227ddc6df
  ```bash
  cd {PATH/TO/XML/DATA/DUMP}
  curl https://gist.githubusercontent.com/hotzenklotz/20c423b1d8f227ddc6df/raw/759555e95a0b8182eecbeee626a0ed8bf8353787/stackoverflow.sql > stackoverflow.sql
  // manually replace 'ABSOLUTE_PATH_TO_XML_FILE' in SQL script
  subl stackoverföow.sql
  subl stackoverflow.sql
  mysql -u root -h 127.0.0.1 < stackoverflow.sql
  ```

3. Run Ruby script from link above to unescape some XML strings.
  ```bash
  cd {PATH/TO/XML/DATA/DUMP}
  curl https://gist.githubusercontent.com/hotzenklotz/20c423b1d8f227ddc6df/raw/ea055978b7b7a449eed496a28bbdf4fd79e653c7/unespace.rb > unescape.rb
  ruby ./unescape.rb
```

### MySQL CLI
Just some useful commands when working with MySQL.

```sql
SHOW DATABASES;

USE {database};

DROP DATABASE {database};

SHOW TABLES;
```
A good summary can be found [here](https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial).
### Cleaning the data 
TODO