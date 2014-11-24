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

1. Login to 127.0.0.1 (not `localhost`) with the default user for MySQL is `root` (no password)
2. Create DB `stackoverflow`

There is a great SQL script here to set up the DB Schema. The link also includes a ruby importer:
https://gist.github.com/gousiosg/7600626

### Cleaning the data 
TODO