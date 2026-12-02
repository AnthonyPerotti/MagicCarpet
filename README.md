MagicCarpet
======

A Bukkit Minecraft Server Mod.

[http://dev.bukkit.org/server-mods/magiccarpet/](http://dev.bukkit.org/server-mods/magiccarpet/)

Compilation
-----------

We use maven to handle our dependencies.

* Install [JDK 25](https://adoptium.net/)
* Install [Maven 3.9+](https://maven.apache.org/download.cgi)
* Check out this repo and: `mvn clean package`
* The plugin jar is created at `target/MagicCarpet.jar`

Compatibility
-------------

Built for Minecraft 26.3 servers (Paper, Spigot or Purpur) running on Java 25.
Optional integrations: Vault (economy), WorldGuard 7 and NoCheatPlus.

Carpet materials use the modern names, e.g. `glass`, `oak planks`,
`red wool`, `lime stained glass`, `blue terracotta` or `white concrete`.
Use `/mc <color>` to recolor a wool, stained glass, terracotta or concrete carpet.