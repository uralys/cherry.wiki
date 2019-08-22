## Test Google Play Billing 

https://developer.android.com/google/play/billing/billing_testing#testing-subscriptions
--> general account settings, email list for users to use test cards

## Deploying on iOS simulator
- rename `.ipa` to `.zip`
- extract to get the `.app`
- run and copy to simulator:
```sh
[Cherry] xcrun simctl list | grep Booted                                                                                                                                
iPhone 8 (6939B6EC-52EA-4B69-A644-D4BED5E18B87) (Booted)

[Cherry] xcrun simctl install 6939B6EC-52EA-4B69-A644-D4BED5E18B87 ~/Projects/releases/_builds/Kodo.app
```

## testing universal links on iOS simulator
```
xcrun simctl openurl booted https://www.uralys.com/router/kodo
```

## displaying logs for iOS simulator
```
xcrun simctl spawn booted log stream --predicate 'processImagePath endswith "Exalt"'
```

## more:
https://www.iosdev.recipes/simctl/