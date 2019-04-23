## debug on devices

<details>
  <summary>apk tools</summary>

install on device
```
adb install -r /Users/mad/Projects/releases/_builds/Exalt.apk
```

logs on device
```
adb logcat -s Corona
```

unzip an apk to read .xml
```
apktool d kodo.apk && cat kodo/AndroidManifest.xml
```

emulate deeplinks
```
adb shell am start -W -a android.intent.action.VIEW -d kodo://<YOUR_ROUTE> com.uralys.kodo
```

</details>

<details>
  <summary>ios tools</summary>

- https://github.com/ios-control/ios-deploy
- https://github.com/ealeksandrov/ProvisionQL

</details>


## particle effects
- http://www.effecthub.com/particle2dx
- [book](https://books.google.fr/books?id=wTaJjotNVMEC&pg=PA225&lpg=PA225&dq=game+performance+how+many+system+of+particles+at+the+same+time&source=bl&ots=iAGcpvy865&sig=ACfU3U0X1K0IrOqR-G9zO2lAb_j3pLNeAw&hl=fr&sa=X&ved=2ahUKEwjqiOr-mInhAhUv1eAKHaILCh8Q6AEwBHoECAUQAQ#v=onepage&q=game%20performance%20how%20many%20system%20of%20particles%20at%20the%20same%20time&f=false) 
- https://forums.coronalabs.com/topic/54190-particles-trail-effect/
- (http://particle2dx.com/)

<details>
  <summary>blend</summary>

blend [function](https://www.khronos.org/registry/OpenGL-Refpages/es2.0/xhtml/glBlendFunc.xml)

![](https://user-images.githubusercontent.com/910636/54491589-f05b9d00-48bf-11e9-8456-28db8f98835a.jpeg)

</details>

## corona advanced:
<details>
  <summary>custom easing</summary>

from https://forums.coronalabs.com/topic/69727-how-would-i-customize-an-easing-function/

```
   local shakeEasing = function(currentTime, duration, startValue, targetDelta)
      local shakeAmplitude = amplitude
      local timeFactor  = (duration-currentTime)/duration
      local scaledShake = (timeFactor*shakeAmplitude)+1
      local randomShake = math.random(scaledShake)
      return startValue + randomShake - scaledShake * 0.5
   end

   transition.to(obj , { time = 1000, x = obj.x, y = obj.y, transition = shakeEasing} )
```

You can find the original Robert Penner easings here:
https://github.com/EmmanuelOga/easing/blob/master/lib/easing.lua

</details>

<details>
  <summary>bitmap texts | ponyfont</summary>

https://github.com/ponywolf/ponyfont

</details>


<details>
  <summary>transition2</summary>

https://github.com/rannerboy/corona-transition2

</details>

## other libs:
- shadows: https://bitbucket.org/reneaye/corona-2d-shadow-system/overview
- filters: https://docs.coronalabs.com/guide/graphics/effects.html#filter.bloom
- puggle: https://gitlab.com/grahamranson/Puggle

## assets
#### icons
- https://freebiesbug.com/psd-freebies/bjango-app-icon-templates/

#### photos
https://www.pexels.com/

#### sprites
- https://romannurik.github.io/AndroidAssetStudio/
- https://graphicmama.com/blog/free-vector-images-for-commercial-use/
- https://craftpix.net/freebies/
- http://unluckystudio.com/category/freegameart/
- https://kenney.nl/assets
- https://mobilegamegraphics.com/product-category/all_products/freestuff/
- https://marketplace.yoyogames.com/browse/latest?filte
- http://freegameassets.blogspot.com/
- http://www.supergameasset.com/free-game-assets
- https://www.reinerstilesets.de/

## read
- https://developer.nvidia.com/Vulkan
- https://devblogs.nvidia.com
- https://www.gamesparks.com/blog/game-producers-battle-for-retention/