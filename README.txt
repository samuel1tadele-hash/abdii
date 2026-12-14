BUILD THE APK (no Android Studio needed)
1. Edit app/src/main/res/values/strings.xml -> paste your Apps Script /exec URL.
2. Create a free GitHub repo, upload ALL these files (keep the .github folder).
3. Repo -> Actions -> "Build APK" -> Run workflow. After ~3 min download
   "AbdiTickets-apk" -> app-debug.apk -> install on the phone (allow "unknown sources").

OR open this folder in Android Studio -> Build > Build APK(s).

Apps Script deployment must be: Execute as "Me", Who has access "Anyone".
After editing Apps Script code, Deploy > Manage deployments > New version (the URL stays the same).

Separate Admin / Employee apps: copy the project, change app_url to ...exec?role=admin (or ?role=employee),
and change applicationId in app/build.gradle (e.g. com.abdi.guder.admin) and app_name.
