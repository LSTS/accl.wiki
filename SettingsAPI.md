The Preferences of user should be persistent between usage and customizable.
<br>
To better portability an external 
[csv](http://en.wikipedia.org/wiki/Comma-separated_values)
file associated with a [profile](http://developer.android.com/reference/android/provider/Settings.html) can be saved and loaded anytime.

#### Incode Settings

For incode settings, the annotation `@ACCLSetting` can be used with category and a description in any field of your Activity, Fragment or Service. These Annotated fields will be loaded and updated uppon need on the `onResume()` methods of Activity and Fragment and on the constructor of Service.
<br>
There are 4 types supported: Boolean, Integer, String and a set of Strings; if you annotate another type it will be treated as a String obtained from the Java 
[`toString()`](http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#toString()) 
method; the set of Strings allow you to have a String setting with a fixed static set of possibilities, the first (index[0]) will be considered the default value.
<br>
The name and value of the setting will be the field's.
<br>
On the absence on the Annotation of category, `other` category will be used.
<br>
On the absence on the Annotation of description an empty String `""` will be used.

<br>

#### Accessing these settings

Both settings created via the `csv` file and through the java `@ACCLSetting` annotation can be acessed globally in any component of the application through the 
[`Settings`](https://github.com/LSTS/accl/blob/master/androidlib/src/main/java/pt/lsts/accl/settings/Settings.java)
class via the corresponding type associated method:
<br>
* `getInt(key,default value)`
* `getBoolean(key,default value)`
* `getString(key,default value)`
<br>
The second argument `default value` will be returned if no setting with that `key` exists and thus can be used as a debug measure.


#### Using `default_settings.csv` file

In order to inittially copy the `default_settings.csv` file from assets and load its values if none exist yet. You should call the method `Settings.initSettings(getBaseContext());` on the initiallization of your application by extending the Android's
[Application class](http://developer.android.com/reference/android/app/Application.html).
This is done in the 
[Settings Example](https://github.com/LSTS/accl/tree/master/src-examples/android/Settings).