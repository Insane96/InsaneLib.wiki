* [Modules](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-7683d80a042ca46516bd06a9b89434c17d32b648ce98249928f64291bb2149fd) 
  * `loadConfig()` must be removed
  * [`init()` must be called in mod's constructor](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-c65f05153ab7628b2d9e1d5747e8e177b1fad56d5090fb3e83b608f0c9a916fe) (and removed from CommonConfig loading)
  * should have static Modules initialized in `init()`  
E.g.  
```java
public class Modules {
    public static Module BaseModule;

    public static void init() {
        BaseModule = Module.Builder.create(ShieldsPlus.RESOURCE_PREFIX + "base", "Shields Plus")
                .canBeDisabled(false)
                .enabledByDefault(true)
                .setDescription("description here")
                .build();
    }
}
```  

* Config
  * [`ModConfigEvent` can be removed from Config and Module.loadFeatures(modId, classLoader, builder) must be called in CommonConfig's constructor](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-04952a9fb6097d6871d21c9480c5eeb9e25edfe07f48354d10e6841a3b22a610)
* [Modules classes can be removed](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-3529f031bd0217a8603582a68ff11d4593fe6106b82f6e84a82777bbbd525550)
* [Features must be Attributed with `@LoadFeature` specifying `module`](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-560cbef87b8495f3fd9446f8e28b11892242b5bb2d94a506517286ded8fd433e)
  * Features constructor must have `Module, boolean, boolean` as params
  * [loadConfigOptions](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-560cbef87b8495f3fd9446f8e28b11892242b5bb2d94a506517286ded8fd433eR49) and [readConfig](https://github.com/Insane96/PathToDirt/commit/5532125e06d86850d2e88760e213574e7957d08d#diff-560cbef87b8495f3fd9446f8e28b11892242b5bb2d94a506517286ded8fd433eR60) can be overridden to load and read custom configs
  * Add `@Config` (can have min and max values) and `@Label` to normal config options (and make them static), otherwise override `loadConfigOptions` and `readConfig` 
  * Change methods called externally to static and use `Feature.isEnabled(Class<? extends Feature>)` to check if a feature is enabled