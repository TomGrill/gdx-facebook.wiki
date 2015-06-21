Before you can use gdx-facebook you have to set up a new app at https://developers.facebook.com/apps/

## Additional steps:

### Android
1. Add a new platform Android.
2. Enable Single Sign On
3. Add the key hashes of your debug and certificate. Read this to find out how to do that. https://developers.facebook.com/docs/android/getting-started/

### iOS
1. Add a new platform iOS
2. Enable Single Sign On
3. Add the Bundle ID. (Must be same as your robovm.properties->app.id value.)