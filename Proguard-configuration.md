To build the app with proguard please add the following code to your proguard config file:

```

	##---------------Begin: proguard configuration for Ubudu  ----------
	-keep class com.ubudu.**
	-keepclassmembers class com.ubudu.** { *; }
	-keep enum com.ubudu.**
	-keepclassmembers enum com.ubudu.** { *; }
	-keep interface com.ubudu.**
	-keepclassmembers interface com.ubudu.** { *; }
	##---------------Begin: proguard configuration for Ubudu  ----------


	##---------------Begin: proguard configuration for Ormlite  ----------
	-keepattributes *DatabaseField*
	-keepattributes *DatabaseTable*
	-keepattributes *SerializedName*
	-keep class com.j256.**
	-keepclassmembers class com.j256.** { *; }
	-keep enum com.j256.**
	-keepclassmembers enum com.j256.** { *; }
	-keep interface com.j256.**
	-keepclassmembers interface com.j256.** { *; }
	##---------------End: proguard configuration for Ormlite  ----------


	##---------------Begin: proguard configuration for Gson  ----------
	# Gson uses generic type information stored in a class file when working with fields. Proguard
	# removes such information by default, so configure it to keep all of it.
	-keepattributes Signature

	# For using GSON @Expose annotation
	-keepattributes *Annotation*

	# Gson specific classes
	-keep class sun.misc.Unsafe { *; }
	#-keep class com.google.gson.stream.** { *; }

	# Application classes that will be serialized/deserialized over Gson
	-keep class com.google.gson.examples.android.model.** { *; }
	##---------------End: proguard configuration for Gson  ----------


```