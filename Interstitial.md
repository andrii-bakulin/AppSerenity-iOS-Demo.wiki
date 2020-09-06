Add in top of code:

```
#import "AppSerenityInterstitial.h"
```

## Check Interstitial banner is ready
```
    BOOL isReady = [AppSerenityInterstitial isReady];
```

## Show Interstitial banner
```
    [AppSerenityInterstitial showAd];
```
OR
```
    BOOL isInterstitialShowed = [AppSerenityInterstitial showAdWithCallback:^{
        // AdBanner did close
    }];

    if( isInterstitialShowed == NO )
    {
        /* do some logic because callback will not be called */
    }
```
if in some cases AppSerenity cannot show banner (for example if it not ready) method will return `NO`
