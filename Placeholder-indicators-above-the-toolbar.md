DarkWaterAPI supports PlaceHolder actionbar indicators for players.
To register an indicator, you need to do the following:

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.exceptions.IndicatorException;
import kiinse.plugins.darkwaterapi.api.indicators.Indicator;
import kiinse.plugins.darkwaterapi.api.indicators.IndicatorManager;

public class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

    private void registerIndicator() throws IndicatorException {
        Indicator indicator = Indicator.valueOf(this, "%test_indicator%", 0);
        IndicatorManager indicatorManager = getDarkWaterAPI().getIndicatorManager();
        indicatorManager.register(this, indicator);
    }
}

```

After these actions, the actionbar on the left (if there are more indicators at positions 1,2, etc.) will display placeholder %test_indicator% with a refresh rate of once per second.

**This function is active only if the PlaceHolderAPI plugin is present.**