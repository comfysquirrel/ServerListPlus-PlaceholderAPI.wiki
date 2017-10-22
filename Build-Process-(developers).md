Put the [ServerListPlus jar](https://github.com/Minecrell/ServerListPlus/releases) into the root project directory, then right click > add as library. Open project settings > modules and set the scope on ServerListPlus to "Provided"
```
mvn package
```

[When ServerListPlus gets a maven repo](https://github.com/Minecrell/ServerListPlus/issues/173) we can use that instead of manually adding the jar.