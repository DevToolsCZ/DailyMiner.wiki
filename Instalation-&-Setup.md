# Instruction for Instalation

Download Plugin and copy or move into folders with plugins.
Go Restart Plugin this is Finish.

# Instruction for Setup
Default Configuration of DailyMiner:
```yml
DailyMiner:
  prefix: '&f[&2DAILY_MINER&f] &7'
  blocked_mining: 'You are now blocked for mining [block] [time]'
  blocks:
    GOLD_ORE:
      max_to_break: 128
    IRON_ORE:
      max_to_break: 128
    COAL_ORE:
      max_to_break: 128
    LAPIS_ORE:
      max_to_break: 128
    DIAMOND_ORE:
      max_to_break: 128
    REDSTONE_ORE:
      max_to_break: 128
    EMERALD_ORE:
      max_to_break: 128
    NETHER_QUARTZ_ORE:
      max_to_break: 128
```

* max_to_break is maximum of breaked blocks. You can setup your value.
* prefix: is only cosmetic value you can setup your prefix and your colors.
* blocked_mining is only message but must have in message placeholders.
* blocks: Must by validated with https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html.

## Example Configuration
```yml
DailyMiner:
  prefix: '&f[&2MINER_BLOCKER&f] &7'
  blocked_mining: 'You can't break block [block] on time [time]'
  blocks:
    SAND:
      max_to_break: 520
    STONE:
      max_to_break: 520
```

## Blocked Mining
Data saved in player_cache.yml.
When 20 minutes expires player can break blocks.