DarkWaterAPI provides a convenient Bukkit Scheduler control.
Each scheduler must have its own class inherited from Scheduler.

```java
@SchedulerData(
        name = "TestSchedule ", // The default value here is a set of random characters
        delay = 0L, // Default value
        period = 20L // Default value
)
public class TestSchedule extends Scheduler {

    public TestSchedule(DarkWaterJavaPlugin plugin) {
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
```

Then we register it in the SchedulersManager

```java
public final class TestPlugin extends DarkWaterJavaPlugin {

    private SchedulersManager schedulersManager;

    @Override
    public void onStart() throws Exception {
        schedulersManager = getDarkWaterAPI().getSchedulersManager();
        schedulersManager.registerScheduler(new TestSchedule(this));
    }

    @Override
    public void onStop() throws Exception {
        schedulersManager.unregister(new TestSchedule(this));
    }

    public void manuallyStart() {
      // It is also possible to run this class yourself.
      Scheduler scheduler = new TestSchedule(plugin);
      scheduler
              .setName("Name")
              .setPeriod(20L)
              .setDelay(0L)
              .start();
    }

}

```