### Introdution:
<p>The objective is to define a basic architecture which allows reuse fragments / activities libraries. It is intended to facilitate contribution of multiple users. It should be simple and well documented.
</p>

### Java packages:

##### pt.lsts.accl
Main package containing the extension of Android's [Application](http://developer.android.com/reference/android/app/Application.html) and initializations of [Singleton](http://en.wikipedia.org/wiki/Singleton_pattern) classes
##### pt.lsts.accl.activities
All application's [Activities](http://developer.android.com/guide/components/activities.html)
##### pt.lsts.accl.comms
All Communications related Classes.
##### pt.lsts.accl.feedback
Physical Android device feedback. i.e.: Vibration, Audio, Alerts, Notifications.
##### pt.lsts.accl.fragments
All application's [Fragments](http://developer.android.com/guide/components/fragments.html)
##### pt.lsts.accl.handlers
All application's handlers.
##### pt.lsts.accl.listenners
All application's listenners.
##### pt.lsts.accl.managers
All application's managers.
##### pt.lsts.accl.pos
Positioning related classes.
##### pt.lsts.accl.settings
Settings, Options, Preferences, Profiles, All user customization related classes.
##### pt.lsts.accl.subscribers
All Subscribers classes which sole purpose is to implement IMCSubscriber and handle IMC messages.
##### pt.lsts.accl.sys
Different systems related classes.
##### pt.lsts.accl.ui
UI related classes with possible subpackages.
##### pt.lsts.accl.util
Various utilities with possible subpackages.