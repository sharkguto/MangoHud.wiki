# steam configuration examples

## using gamemode with mangohud

* Call of duty 1

```bash 
gamemoderun mangohud __GL_ExtensionStringVersion=17700 PROTON_NO_ESYNC=1 __GL_THREADED_OPTIMIZATIONS=1 DXVK_FILTER_DEVICE_NAME="GeForce GTX 1050 Ti" MANGOHUD=1 %command% +set r_ignorehwgamma 1
```

* Call of duty 2

```bash
gamemoderun mangohud PROTON_NO_ESYNC=1 __GL_THREADED_OPTIMIZATIONS=1 DXVK_FILTER_DEVICE_NAME="GeForce GTX 1050 Ti" MANGOHUD=1 %command%
```

* Call of duty 5 world at war

```bash
gamemoderun mangohud  DXVK_FILTER_DEVICE_NAME="GeForce GTX 1050 Ti" MANGOHUD=1 %command%
```

* CS GO

```bash
gamemoderun mangohud MANGOHUD_DLSYM=1 MANGOHUD=1 %command% -vulkan -nojoy -novid -tickrate 128 -refresh 120 -full
```

* Dota 2

```bash
gamemoderun mangohud MANGOHUD=1 %command% -vulkan -vconsole
```
