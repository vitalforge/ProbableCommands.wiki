# Initialize
```java
public class MyExstension extends Exstension {

}
```

# Custom events
> Events for functional tag `on`

```java
public class CustomEvents extends Exstension {
    @Override
    public onEnable() {
        getEventManager().registerEvent("lightning")
    }

    @EventHandler
    public void onLightningStrike(LightningStrikeEvent e) {
        getEventManager().sendEvent("lightning")
    }
}
```