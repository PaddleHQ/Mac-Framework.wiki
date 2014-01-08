When preparing to release your app, you should code sign it using your developer id. As part of this process you should ensure that all included frameworks are also code signed using your developer id.

After following the Paddle framework setup documentation, you should have already created a Copy Files Build Phase. You now need to create a Run Script Build Phase, which can be found under `Editor->Add Build Phase->Add Run Script Build Phase`. 

Once you've done this, you should have a new Run Script Build Phase just after your Copy Files Build Phase.

![Run Script Build Phase](https://s3-eu-west-1.amazonaws.com/louis-harwood/clients/Paddle/run-script-build-phase.png)

In the script field, paste in the following, making sure to include your actual developer id:
```
LOCATION="${BUILT_PRODUCTS_DIR}"/"${FRAMEWORKS_FOLDER_PATH}"
IDENTITY="Developer ID Application: YOUR DEVELOPER ID"
codesign --verbose --force --sign "$IDENTITY" "$LOCATION/Paddle.framework/Versions/A"
```

Build your app as usual and the Paddle framework will now be code signed along with the rest of your app.