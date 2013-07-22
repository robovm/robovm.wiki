```
mvn release:clean
mvn -Dgpg.keyname=<key> release:prepare
mvn release:perform
```
