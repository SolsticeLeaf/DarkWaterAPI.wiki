In version **1.3.5**, it became possible to receive data via Rest. By default, plugins pass authors, description, version, main version.

To change the transferred data, it is necessary to overwrite the **getPluginData()** method in the main class inherited from DarkWaterJavaPlugin.

```java
@Override
public JSONObject getPluginData() {
   //org.json.simple.JSONObject
   var map = new HashMap<String, String>();
   map.put("test", "hello!");
   return new JSONObject(map);
}
```

After this action, when sending a GET request to **http://ip:port/service/darkwater**, you can get Json containing the "YourPlugin" key, where you can find the "test" key.

DarkWaterAPI also provides several REST services:

```yaml
1. localhost:port/service name/ping?ip={IP} - View ping from the specified ip address to the server
2. localhost:port/service name/data - Viewing Server Data
3. localhost:port/service name/plugins - View all plugins
4. localhost:port/service name/darkwater - View data of all plugins using DarkWaterAPI ***
5. localhost:port/service name/execute?cmd={COMMAND} - Command usage ***
6. localhost:port/service name/code?player={Player name}&exponent={RSA Exponent}&modulus={RSA Modulus} - Sends the code to the player, and also returns it in encrypted form ***
7. localhost:port/service name/code?uuid={Player uuid}&exponent={RSA Exponent}&modulus={RSA Modulus} - Sends the code to the player, and also returns it in encrypted form ***

*** - Disabled if REST authorization is disabled
```