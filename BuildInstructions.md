#### Pre-requirements
* [JDK 7 or above](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) (last tested with Java version 1.8.0_60)
<br>
* [Ant Build System](http://ant.apache.org/bindownload.cgi) (last Tested with Ant 1.9.3)
<br>
* [Gradle Build System](https://gradle.org/gradle-download/) (last tested with Gradle 2.4)

#### Clone Github Project
Use this command to clone project incluinding its modules:
<br>
`$git clone --recursive https://github.com/LSTS/accl.git`
<br>
You need to specify the location of Android SDK, usually its `/home/user/android/sdk`, in the file [local.properties](https://github.com/LSTS/accl/blob/master/androidlib/local.properties).
<br>
Change to the main folder of the project and build the library files with ant:
<br>
`$cd accl`
<br>
`$ant`
<br>
Include the files in `outputs/` folder in your project, and you are ready to go.
<br>
`accl.jar` includes only the Java core. Can be used outside Android Environment.
<br>
`accl.aar` includes the Java core plus the Android Components including Activity, Fragment and Service which you should extend and use in your app for better consistency.