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
2. Create DB `stackoverflow`
3. Set up DB Schema and import SQL with this script: https://gist.github.com/gousiosg/7600626
```bash
msyql
```
4. Run Ruby script from link above to unescape some XML strings.
```bash
ruby ./unescape.rb
```

### Cleaning the data 
TODO