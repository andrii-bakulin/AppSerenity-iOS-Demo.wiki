Add in top of code

```
#import "AppSerenityRewardedVideo.h"
```

## Check is Rewarded Video ready
```
    BOOL isReady = [AppSerenityRewardedVideo isReady];
```

## Show Rewarded Video with callback call
```
    [AppSerenityRewardedVideo playInViewController:self
                                      withCallback:^(BOOL success)
     {
            if( success )
            { /* Do Reward */ }
            else
            { /* Ignore Reward */ }
     }];
```
