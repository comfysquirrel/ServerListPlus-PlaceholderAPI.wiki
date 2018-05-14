### Installation
This plugin only works when it is installed on Spigot along with [**ServerListPlus**](https://github.com/Minecrell/ServerListPlus) and [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245/).
(Bungee support coming soon)

### Configuration
It adds the `placeholderapi_players` placeholder for you to use in the [ServerListPlus config](https://github.com/Minecrell/ServerListPlus/wiki/Placeholders).

Format:
```
%placeholderapi_players(@server)(,limit)(|separator)`format{with_papi_placeholders}`%
```
[PAPI placeholders](https://www.spigotmc.org/wiki/placeholderapi-placeholders/)

Example:
```
%placeholderapi_players,5`{vault_prefix}{player_name}`|
%
```