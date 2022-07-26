DarkWaterAPI keeps track of the number of different types of mobs killed by players and records them.
To get a quantity for a specific type:

```java
DarkWaterStatistic stats = plugin.getDarkWaterAPI().getDarkWaterStatistic();
Statistic playerStats = stats.getPlayerStatistic(player);
plugin.sendLog("Creeper kills: " + playerStats.getStatistic(EntityType.CREEPER));
```

You can also get all the statistics of the player:

```java
DarkWaterStatistic stats = plugin.getDarkWaterAPI().getDarkWaterStatistic();
Statistic playerStats = stats.getPlayerStatistic(player);
Map<EntityType, Integer> allStats = playerStats.getAllStatistic();
```