### Without a Custom Instance ( Recommended )
```java
# Get a JShader instance
JShader shader = JShader.instance();
# WARNING: Do not call shader.load() because it is used to load the JavaScript engine.

# Get a checker instance
boolean shaded = shader.getChecker(MyCustomClass.class).check();

# If already shaded return.
if (shaded) return;

# Create an instance to shade
MyCustomClass custom = new MyCustomClass();
# Shade it
shader.getShader().shade(MyCustomClass.class, custom);
```

### With a Custom Instance ( Not Recommended )
```java
JShader shader = JShader.instance(myPlugin);
# Same code of the normal instance but without the first line.
```

