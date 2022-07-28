DarkWaterAPI supports PlaceHolder actionbar indicators for players.
To register an indicator, you need to do the following:

```java
Indicator indicator = Indicator.valueOf(plugin, "%test_indicator%", 0);
IndicatorManager indicatorManager = DarkWaterAPI.getInstance().getIndicatorManager();
indicatorManager.registerIndicator(plugin, indicator);
```

After these actions, the actionbar on the left (if there are more indicators at positions 1,2, etc.) will display placeholder %test_indicator% with a refresh rate of once per second.

**This function is active only if the PlaceHolderAPI plugin is present.**