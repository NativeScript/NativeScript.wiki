# The Basics
- [Official docs article](https://docs.nativescript.org/angular/ui/layouts/layouts)
- Measure and Layout
- [`measure`, `onMeasure`, `layout`, `onLayout`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view.d.ts#L414-L495)
- IOS native measure - [`measureNativeView`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/utils/layout-helper/layout-helper.ios.ts#L23)
- IOS native layout -  [`layoutNativeView`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view.ios.ts#L212)
- Android native measure - [`measureNativeView`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/utils/layout-helper/layout-helper.android.ts#L41)
- Android native layout - [`layoutNativeView`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view.android.ts#L497-L501)
- `requestLayout()`

# IOS
1. Layout entry points:
[layoutView method](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view-helper/view-helper.ios.ts#L65-L95)
called in `viewDidLayoutSubviews` for [Page](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/page/page.ios.ts#L287) and [`UILayoutViewController`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view-helper/view-helper.ios.ts#L283)
1. Setting frames/transforms - [`_setNativeViewFrame`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view.ios.ts#L160)
1. Safe area - [`expandBeyondSafeArea`](expandBeyondSafeArea) and [`shrinkToSafeArea`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/core/view/view-helper/view-helper.ios.ts#L117)
1. [`safeAreaInsets`](https://developer.apple.com/documentation/uikit/uiview/2891103-safeareainsets?language=objc) and [`additionalSafeAreaInsets`](https://developer.apple.com/documentation/uikit/uiviewcontroller/2902284-additionalsafeareainsets?language=objc)

# Android
1. [`CommonLayoutParams`](https://github.com/NativeScript/nativescript/blob/master/tns-core-modules-widgets/android/widgets/src/main/java/org/nativescript/widgets/CommonLayoutParams.java#L21)

# Bonus
1. [`AbsoluteLayout Android`](https://github.com/NativeScript/nativescript/blob/master/tns-core-modules-widgets/android/widgets/src/main/java/org/nativescript/widgets/AbsoluteLayout.java#L13)
1. [`AbsoluteLayout IOS`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/layouts/absolute-layout/absolute-layout.ios.ts#L5)
1. [`ProxyViewContainer`](https://github.com/NativeScript/nativescript/blob/master/nativescript-core/ui/proxy-view-container/proxy-view-container.ts#L16)