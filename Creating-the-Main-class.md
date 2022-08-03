For many functions to work, DarkWaterJavaPlugin must be used instead of JavaPlugin inheritance in the main plugin class.

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;

public final class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        // Code at startup
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

}
```