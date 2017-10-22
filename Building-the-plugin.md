First, put the [ServerListPlus jar](https://github.com/Minecrell/ServerListPlus/releases) into the root project directory (once it has a maven repo we can switch to that)
```
mvn install:install-file -Dfile=ServerListPlus-3.4.7-Universal.jar -DgroupId=net.minecrell -DartifactId=serverlistplus -Dversion=3.4.7 -Dpackaging=jar
mvn package
```