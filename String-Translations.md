# Instructions for creating translations

This page explains how to add localizations to A2DP Volume, or any Android app actually.

This app has no revenue.  This is a free, open source project and the app contains no ads of revenue generating content of any kind.  We will not pay for contributions of any kind but certainly welcome free contributions to the app.  

# Introduction 

Android handles localization of text strings by using localized XML files.  When an Android app is first created, a folder is also created in the `res` folder called values.  The values folder is where the default 'strings.xml' file is created.  This file is basically a 2-column table.  The first column is for the variable name and the second column has the string associated with that name.  Anytime the app refers to that variable, the string will be inserted in its place.  Here is an example of one row from the XML:

'<string name="ListName">Bluetooth Geräte</string>'

The variable name is after the 'name=' and the actual string ins between the '> <' brackets.

Adding another language is just a matter of creating another 'strings.xml' file in a localization folder. The folder naming follows [ISO 639-1[( https://www.loc.gov/standards/iso639-2/php/code_list.php). For instance, German would be in the 'values-de' folder. The default (English) folder is just called 'values'. Those folders can be found here: [https://github.com/jroal/701display/tree/main/APK/mobile_701/android/app/src/main/res](https://github.com/jroal/701display/tree/main/APK/mobile_701/android/app/src/main/res) for this project. More details about Android translations can be found here:
http://developer.android.com/guide/topics/resources/localization.html

# Creating and editing using the Android Studio translations editor

Android Studio has a Translations file editor that brings up all the strings files together so you can edit them side-by-side.  In Android Studio open the '/src/res/values/strings.xml' file.  At the top right of the editor window you will see a link to *open editor*.

<img width="918" height="423" alt="image" src="https://github.com/user-attachments/assets/98e2a63a-e183-4cb1-bed9-95e1fb8d8347" />

<img width="790" height="500" alt="image" src="https://github.com/user-attachments/assets/0461fbca-d7f9-4283-9165-b8fd42d54afa" />

# Creating localized strings using Eclipse Localization Files Editor 

The best tool I have found for managing localized strings in Android Studio. It opens all the strings.xml files together and shows each language side-by-side. Creating another language is just a matter of inserting another column. The easiest way to do this is by using it's translate column feature. This will attempt to translate the strings to the desired language using Google Translate. These translations are not very good and should not be used.  However, it does automatically create the right directories and strings.xml file for you. Now you can just replace the auto translated strings with the correct ones and save. 

See [Android Studio documentation](https://developer.android.com/guide/topics/resources/localization.html) on the translations editor and localization.

# Creating localized strings using Notepad++ 
Another way to do the translations is to edit the strings.xml file using an XML editor such as Notepad++.  You can download Notepad++ free here: https://notepad-plus-plus.org/
Using Notepad++ would will need to know specifically where to edit, making sure you don't change the variable names. The strings are between the '> <'. Its generally best to open the original strings.xml file and then make a copy and edit the new strings.xml file.  Look at them side-by-side.  In order to understand what each string means, you can search for it in the code.

# Integrating translations into the app 

This can be done several ways. You can simply email me the strings.xml that you translated and I will insert it into the proper directory.  

The other method would be to push the charges back to the GitHub server. I will need to make you a developer to do that. Let me know if this is your desired path.

Start the first time by creating a local clone. You will now have all the project files and the repository locally. Add only the files and folders you are planning to own using git. Now when you push, only those files will go back to the repository on the server.

If you push using Git, you will need to follow these steps:

 - Pull the latest changes using Git
 - Update your project using the update function in Git
 - Open the project in and make your changes
 - Save your changes
 - Commit changes using Git
 - Push your changes back to the server using Git.

Alternatively you can:

 - Download the latest strings.xml file.
 - Change all the strings to the language of choice.
 - Attach the new strings.xml file to the issue to complete the translations.

# Can you help with translations? 

If you would like to add a language to this app please post an issue in the issues list. We work the issues in that list to create a release. This can go very quickly by:

 - Download the latest strings.xml file.
 - Change all the strings to the language of choice.
 - Attach the new strings.xml file to the issue to complete the translations.

# Running translations to sync with Flutter

All UI strings now live in res/values/strings.xml, including the app label, the overlay notification and every Flutter screen string. English is the default.

How it works: Flutter code can't read Android's strings.xml directly. So [tool/gen_l10n.dart](APK/mobile_701/tool/gen_l10n.dart) converts every res/values*/strings.xml into lib/l10n/app_<locale>.arb and then runs flutter gen-l10n. The .arb files are now generated output, so don't edit them by hand.

Adding a language:

Create res/values-fr/strings.xml for French, or res/values-pt-rBR/strings.xml for Brazilian Portuguese. These are Android's usual folder names for [ISO 639-1 plus optional ISO 3166-1 regional codes](https://www.loc.gov/standards/iso639-2/php/code_list.php).

- Copy the English file and translate the text.
- Run dart run tool/gen_l10n.dart from APK/mobile_701.

Conventions in strings.xml:

Strings use Android's positional format (%1$s, %2$d, %%).
The one plural (ble_scanning_with_count) is a standard <plurals> block.

