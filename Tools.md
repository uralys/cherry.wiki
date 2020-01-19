## release/debug on devices

#### corona native
- https://coronalabs.com/blog/2017/07/06/using-plugins-in-corona-native-projects-ios/

<details>
  <summary>apk tools</summary>

generate android keystore
```
keytool -genkey -v -keystore XXXXXX.keystore -alias com.uralys.XXXXXX -keyalg RSA -keysize 2048 -validity  99999
```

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

build info on device (versionCode/versionName)
```
adb shell dumpsys package com.uralys.exalt
```

record the screen (thx @SGS)
```
adb shell screenrecord /sdcard/test.mp4 --bit-rate 32000000 --time-limit 30
```

</details>

<details>
  <summary>ios tools</summary>

- https://github.com/ios-control/ios-deploy
- https://github.com/ealeksandrov/ProvisionQL

</details>

- https://gapid.dev/about/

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

## shaders 
- https://www.shadertoy.com/view/Md2GDw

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

- beziers: https://coronadevelopers.slack.com/archives/C0ASY7G1X/p1570790817018400

## design/prototype:
- https://www.mockplus.com/
- https://getpixelsnap.com/
- https://affinity.serif.com/fr/

## other libs:
- puggle: https://gitlab.com/grahamranson/Puggle
- Penlight: https://github.com/stevedonovan/Penlight
- Spine, 2D animation: http://esotericsoftware.com/
- shadows: https://bitbucket.org/reneaye/corona-2d-shadow-system/overview
- filters: https://docs.coronalabs.com/guide/graphics/effects.html#filter.bloom
- dmc tools: https://github.com/dmccuskey/DMC-Corona-Library

## read
- https://developer.nvidia.com/Vulkan
- https://devblogs.nvidia.com
- https://www.gamesparks.com/blog/game-producers-battle-for-retention/
- https://launchdrawer.com/i-made-react-native-fast-you-can-too-9e61c951ce0

## articles
### game UX tips
- https://uxplanet.org/game-design-ux-best-practices-guide-4a3078c32099

## dynamodb
scan for all items on a property.list not filled:
```
aws dynamodb scan --table-name TABLE --filter-expression 'attribute_not_exists(connectionIds[1])'
```
write to file:
```
aws dynamodb scan ... | cat > plop.json
```
pretty print with `jq`:
```
aws dynamodb scan ... | jq "{count: .Count}"
```