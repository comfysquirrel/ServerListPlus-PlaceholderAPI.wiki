This plugin only works when it is installed on Spigot along with [**ServerListPlus**](https://github.com/Minecrell/ServerListPlus) and [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245/).

It adds the `placeholderapi_players` placeholder for you to use in the [ServerListPlus config](https://github.com/Minecrell/ServerListPlus/wiki/Placeholders).

Example:
```
%placeholderapi_players,5`{vault_prefix}{player_name}`|
%
```
Notes:
- `,5` is the number of online players to show. Omit this to show all the online players.
- If you include `|`, between `|` and the last `%` is the delimiter between players. In this case the delimiter is a new line.
- Inside ``` `` ``` you can use [placeholders from PlaceholderAPI](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) (surrounded with `{}` instead of `%%` to avoid conflicting with the ServerListPlus placeholders). These will be applied to each online player.