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

Items related to REST in the DarkWaterAPI config:

```yaml
rest.enable: false
rest.port: 8080
rest.name: darkwater

rest.auth.enable: true # Enable and disable authentication for Rest requests. If it is disabled, then some requests will be disabled.
rest.auth.type: BEARER # BEARER | BASIC

rest.bearer.expire: 744 # Token expire in hours
rest.bearer.secret: darkwater # Secret word for the HMAC256 algorithm when signing the token.
rest.bearer.users:
  - admin:admin # User:Password
  - darkwater:darkwater # User:Password

# To get a bearer token for a user, you need to send a no auth request to any Rest link.
# The request header must contain the 'user' and 'password' parameters.
# Attention: A token can only be obtained once per user.
# The next time the token can be obtained either after the end of the previous one, or after the plugin is reloaded.

rest.basic.login: darkwater
rest.basic.password: darkwater

rest.service.commands: true # Command Usage Service with REST
rest.service.code: true # Code generator for players when requested via REST

rest.encrypted.data: true # Accept encrypted data via REST or not

# Encrypted data REST: localhost:port/darkwater/code?uuid={ENCRYPTED Player name}&exponent={RSA Exponent}&modulus={RSA Modulus}
# Decrypted data REST: localhost:port/darkwater/code?uuid={Player name}&exponent={RSA Exponent}&modulus={RSA Modulus}
# This parameter applies to command and code services
# To get darkwater public key REST: localhost:port/darkwater/code || localhost:port/darkwater/execute
```
