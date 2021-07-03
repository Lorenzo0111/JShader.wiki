# Getting the script engine instance
```java
// Get the bukkit services manager
ServicesManager manager = Bukkit.getServicesManager();

// Check if JShader has provided the engine
if (manager.isProvidedFor(ScriptEngineManager.class)) {
        RegisteredServiceProvider<ScriptEngineManager> provider = manager.getRegistration(ScriptEngineManager.class);
        Objects.requireNonNull(provider, "Cannot find ScriptEngine from JShader");
        engine = provider.getProvider();
        return;
}

// Warn the user to download JShader
plugin.getLogger().severe("JavaScript engine not found. Consider installing JShader.");
plugin.getLogger().severe("Download it from: https://git.io/Jnq1M");
plugin.getLogger().severe("JavaScript expression will cause errors, do not report it before trying the shader.");
```


***
You can view a full example by clicking [here](https://github.com/Lorenzo0111/RocketPlaceholders/blob/master/src/main/java/me/lorenzo0111/rocketplaceholders/utilities/JavaScriptParser.java).