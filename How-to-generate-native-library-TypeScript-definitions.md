Read about the **android-dts-generator** tool [here](https://github.com/NativeScript/android-dts-generator/blob/master/README.md#finding-package-dependencies).

After using the tool to generate the Fresco jar files call the following command inside the tool:

`java -jar ./build/libs/dts-generator.jar -input /Users/YOURSUSER/Desktop/android-dts-generator/dts-generator/jar-files -super /usr/local/Caskroom/android-sdk/3859397/platforms/android-21/android.jar  -input-generics ../libs/generics.txt -skip-declarations`