## Create scheduler

DarkWaterAPI provides a convenient Bukkit Scheduler control.
Each scheduler must have its own class inherited from Scheduler.

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.schedulers.Scheduler;
import kiinse.plugins.darkwaterapi.api.schedulers.SchedulerData;

@SchedulerData(
        name = "TestSchedule", // The default value here is a set of random characters
        delay = 0L, // Default value
        period = 20L // Default value
)
public class TestScheduler extends Scheduler {

    public TestScheduler(DarkWaterJavaPlugin plugin) {
        super(plugin);
    }

    @Override
    public boolean canStart() {
        // Here you can add a condition under which the bukkit scheduler will be launched when it is registered. This method is optional. It returns true by default.
    }

    @Override
    public void run() {
        // Code that runs every second
    }
}
```
## Register scheduler

Then we register it in the SchedulersManager

```java
import kiinse.plugins.darkwaterapi.api.DarkWaterJavaPlugin;
import kiinse.plugins.darkwaterapi.api.schedulers.Scheduler;
import kiinse.plugins.darkwaterapi.api.schedulers.SchedulersManager;

public final class TestPlugin extends DarkWaterJavaPlugin {

    private SchedulersManager schedulersManager;
    private Scheduler testScheduler;

    @Override
    public void onStart() throws Exception {
        schedulersManager = getDarkWaterAPI().getSchedulersManager();
        // Getting SchedulersManager from DarkWaterAPI

        testScheduler = new TestScheduler(this);
        // Initializing Scheduler

        schedulersManager.register(testScheduler);
        // Registering Scheduler and turn it on
    }

    @Override
    public void onStop() throws Exception {
        schedulersManager.unregister(testScheduler);
        // Unregistering Scheduler and turn it off
    }

    public void manuallyStart() {
        // It is also possible to run this Scheduler yourself.
        testScheduler
                .setName("Name")
                .setPeriod(20L)
                .setDelay(0L)
                .start();
    }
}
```