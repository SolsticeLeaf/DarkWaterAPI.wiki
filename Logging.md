The main class inheriting from DarkWaterJavaPlugin has a **sendLog** method.
This method supports colored text that is not displayed (and does not interfere with reading) of the log file.

```java
public final class TestPlugin extends DarkWaterJavaPlugin {

    @Override
    public void onStart() throws Exception {
        sendLog("Hello World!"); // Sending info log, default text color is green
        sendLog("&cHello World!"); // Sending info log, text color - red
        sendLog(Level.CONFIG, "Hello World!"); // Sending a debug log, the default text color is yellow (Display is enabled in the DarkWaterAPI config file, in the "debug" field)
        sendLog(Level.WARNING, "Hello World!"); // Sending warning log, default text color is yellow
        sendLog(Level.SEVERE, "Hello World!"); // Sending Error log, text color does not change
    }

    @Override
    public void onStop() throws Exception {
        // Shutdown code
    }

}

```