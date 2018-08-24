Read about the **android-dts-generator** tool [here](https://github.com/NativeScript/android-dts-generator/blob/master/README.md).

Use this inside the `dependencies` of the _build.gradle_ of dts-generatort-tool to generate the jar files needed by Fresco:
```
testCompileOnly  "com.facebook.fresco:fresco:1.9.0"
testCompileOnly  "com.facebook.fresco:animated-gif:1.9.0"
```

After using the tool to generate the Fresco jar files (_Finding Package Dependencies_) call the following command inside the tool:

`java -jar ./build/libs/dts-generator.jar -input /Users/YOURSUSER/dts-generator/jar-files -super /usr/local/Caskroom/android-sdk/3859397/platforms/android-17/android.jar  -input-generics ../libs/generics.txt -skip-declarations`

Note that `-input` and `-super` should be set accordingly from your machine:
* `-input /Users/YOURSUSER/dts-generator/jar-files` is specific path where you downloaded the dts-generation-tool
* `-super /usr/local/Caskroom/android-sdk/3859397/platforms/android-17/android.jar` is the path where the Android SDK has been downloaded (by Android Studio or SDK Manager)