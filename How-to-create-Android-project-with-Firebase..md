In this project I'll explain you how to create an Firebase project and how to write to the db.

First you have to edit build.gradle(Project) file.
In the dependencies areas, paste this code

    dependencies {

        classpath 'com.android.tools.build:gradle:2.3.3'
        classpath 'com.google.gms:google-services:3.1.0'
     
    }
and then under jcenter(), paste this code

    maven()
                {
                    url 'https://maven.google.com'
                }

Then in build.gradle(Module:app) file, paste this code at the bottom of the last code block 

    apply plugin: 'com.google.gms.google-services'


From here you have to go to your firebase Console. Open the project you want to work on.
Next to the Overview you will see a gear button, click on it and then click on project setting. Scroll down to "your app" section, click on Add apps and here you have to copy your Android's package name in the "package name" field.

You will find "google-services.json" file on each Firebase project. Download it and add to your android's project on your developer environment. Make sure that "google-services.json" file is in the "app" directory because otherwise it will not work.


Now it depends on your project what kind of project you want to work on. Because at firebase you have several [libraries](https://firebase.google.com/docs/android/setup).
If you want to work with database and with authentication then you have to paste these libraries reference in build.gradle(Module:app) file under the last block of dependencies.

    compile 'com.google.firebase:firebase-database:11.4.2'
    compile 'com.google.firebase:firebase-auth:11.4.2'

