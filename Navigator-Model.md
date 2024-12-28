# Navigator Model

Substratum ships with a 'Navigator' model. So called because it utilises features of the `navigator` global object within the browser.

This currently includes the ability to obtain the following information via Knockout observables:

- Battery Level `(Number)`
- Battery Charging status `(bool)`
- Network Status - `(bool)`

More information on these can be found on MDN
- https://developer.mozilla.org/en-US/docs/Web/API/Battery_Status_API
- https://developer.mozilla.org/en-US/docs/Web/API/Navigator/onLine

## Usage

As with any other JS model, simply list it in your requirements and the observables are ready-to-use.

> NOTE: Not all of these features are supported in every browser. Please ensure appropriate checks for support are performed. As a fallback, if any of the features are not supported in the browser, the corresponding observable will instead return `null` and are never updated by Substratum.

```js
require([
    'Aimes_Substratum/js/model/navigator',
], function (Navigator) {
    // Get current values
    const batteryLevel = Navigator.battery.level();
    const batteryCharging = Navigator.battery.charging();
    const isOnline = Navigator.network.isOnline();
    
    // Do something when values change
    Navigator.battery.level.subscribe((batteryLevel) => {
        console.log(`New battery level: ${batteryLevel}%`);
    });
    Navigator.battery.charging.subscribe((isCharging) => {
        console.log(`Battery charging status changed; it is now ${batteryLevel ? 'charging' : 'not charging'}`);
    });
    Navigator.network.isOnline.subscribe((isOnline) => {
        console.log(`Network status changed. You are now ${isOnline ? 'Online' : 'Offline'}`);
    });
});
```