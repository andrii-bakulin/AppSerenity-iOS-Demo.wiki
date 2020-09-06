## Start

```
#import "AppSerenityAds.h"

@interface CustomViewController : UIViewController <AppSerenityAdsDelegate>
{
    AppSerenityAds* adsInstance;
}

@end
```

## Show/Hide banners

```
- (void)showBanner
{
    if( adsInstance != nil )
        return;

    adsInstance = [AppSerenityAds new];
    [adsInstance startRequestAdsWithDelegate:self];
}

- (IBAction)removeBanner
{
    if( adsInstance == nil )
        return;

    [adsInstance stopRequestAds];
    adsInstance = nil;
}
```

## Require implement 2 methods of `AppSerenityAdsDelegate`

```
- (void)AppSerenityAdsRequireShowBannerView:(UIView*)bannerBox byNetwork:(NSString*)networkId
{
    // Require add banner to hierarchy & set position
    [self.view addSubview:bannerBox];
    [bannerBox setCenter:CGPointMake( self.view.frame.size.width/2.f, self.view.frame.size.height/2.f )];
}

- (void)AppSerenityAdsRequireHideBannerView:(UIView*)bannerBox byNetwork:(NSString*)networkId
{
    // Require drop banner from hierarchy
    [bannerBox removeFromSuperview];
}
```

Next methods are optional:

```
- (void)AppSerenityAdsFailedLoadBannerWithError:(NSString*)error byNetwork:(NSString*)networkId;
- (void)AppSerenityAdsBannerDidRefresh:(UIView*)bannerBox byNetwork:(NSString*)networkId;
- (void)AppSerenityAdsUserActionShouldBegin:(UIView*)bannerBox byNetwork:(NSString*)networkId;
- (void)AppSerenityAdsUserActionDidFinish:(UIView*)bannerBox byNetwork:(NSString*)networkId;
```
