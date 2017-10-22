This plugin only works when it is installed on Spigot along with [ServerListPlus](https://github.com/Minecrell/ServerListPlus).

It adds the `placeholderapi_players` placeholder you can use in the ServerListPlus config.

Example:
```
%placeholderapi_players,5`{vault_prefix}{player_name}`|
%
```
Notes:
- `,5` is the number of players to show. Omit this to show all the online players.
- Between `|` and the closing `%` is the delimiter between players.
- Inside of ``` `` ``` use [placeholders from PlaceholderAPI](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) (surrounded with `{}` instead of the normal `%%` to avoid conflicting with the ServerListPlus placeholders). These will be applied to each online player.