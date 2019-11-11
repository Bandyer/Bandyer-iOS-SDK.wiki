When there is an ongoing call, your view controller could show a banner to highlight the presence of that call.

## Table of contents:

- [Overview](#overview)
- [The CallBannerController](#the-callbannercontroller)

## Overview

To enable this feature, you must use the [CallBannerController](https://docs.bandyer.com/Bandyer-iOS-SDK/BandyerSDK/Classes/CallBannerController.html) class, following those steps.

1. **Reference the controller inside your view controller.**
2. **Alloc and init it.**
3. **Setup it inside viewDidLoad.**
4. **Call show/hide methods.**

## The MessageNotificationController

Inside next code snippets you can find all the implementation required to enable the feature.

```objective-c
@implementation MyViewController

//Reference the controller.
@property (nonatomic, strong) BCKCallBannerController *callBannerController;

//Alloc and init it.
- (instancetype)initWithNibName:(nullable NSString *)nibNameOrNil bundle:(nullable NSBundle *)nibBundleOrNil
{
    self = [super initWithNibName:nibNameOrNil bundle:nibBundleOrNil];
    if (self)
    {
        _callBannerController = [BCKCallBannerController new];
    }

    return self;
}

//Setup it inside viewDidLoad.
- (void)viewDidLoad
{
    [super viewDidLoad];

    self.callBannerController.delegate = self;
    self.callBannerController.parentViewController = self;
}

//Manage the possibility to show/hide the banner view.
- (void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];

    [self.callBannerController show];
}

- (void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    
    [self.callBannerController hide];
}

//-------------------------------------------------------------------------------------------
#pragma mark - Call Banner Controller delegate
//-------------------------------------------------------------------------------------------

- (void)callBannerController:(BCKCallBannerController *_Nonnull)controller willHide:(BCKCallBannerView *_Nonnull)banner
{
   //This method in invoked when the banner is going to be hidden.
   //Here you must handle the state of your view controller accordingly, for example managing the status bar appearance.
}

- (void)callBannerController:(BCKCallBannerController *_Nonnull)controller willShow:(BCKCallBannerView *_Nonnull)banner
{
   //This method in invoked when the banner is going to be shown.
   //Here you must handle the state of your view controller accordingly, for example managing the status bar appearance.
}

- (void)callBannerController:(BCKCallBannerController *_Nonnull)controller didTouch:(BCKCallBannerView *_Nonnull)banner
{
   //This method in invoked when the user thouches the banner.
   //Here you must present Call View controller.
}

@end
```

```swift
class MyViewController: UIViewController {
    //Reference the controller and init it.
    private let callBannerController = CallBannerController() 

    //Setup it inside viewDidLoad.
    override func viewDidLoad() {
        super.viewDidLoad()
    
        callBannerController.delegate = self
        callBannerController.parentViewController = self
   }

    //Manage the possibility to show/hide the banner view.
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
  
        callBannerController.show()
    }

    override public func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)

        callBannerController.hide()
    }
}

//MARK: Call banner controller delegate
extension MyViewController: CallBannerControllerDelegate {

    public func callBannerController(_ controller: CallBannerController, willHide banner: CallBannerView) {
       //This method in invoked when the banner is going to be hidden.
       //Here you must handle the state of your view controller accordingly, for example managing the status bar appearance.
    }

    public func callBannerController(_ controller: CallBannerController, willShow banner: CallBannerView) {
       //This method in invoked when the banner is going to be shown.
       //Here you must handle the state of your view controller accordingly, for example managing the status bar appearance.
    }

    public func callBannerController(_ controller: CallBannerController, didTouch banner: CallBannerView) {
       //This method in invoked when the user thouches the banner.
       //Here you must present Call View controller.
    }
}
```

**That's it!** the steps you've seen are the only steps required to properly show the banner view.


