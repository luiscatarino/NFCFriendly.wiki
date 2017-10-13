Welcome to the NFCFriendly wiki!

For module development follow the following structure:

* nfcfriendly
* modules
  * module1
  * module2
  * ...
* modellibrary

To create a new module here are the steps:

1. Create a new Android project without Activities
2. Insert the following functions in the build.gradle (Module: app) file and rename "$MODULE_NAME" for the name of your module

`
repositories {
    flatDir {
        dirs 'libs'
    }
}` (sets the repositories directory for the project)

`fileTree(dir: 'libs', include: '**/*.aar')
        .each { File file ->
    dependencies.add("compile", [
            name: file.name.lastIndexOf('.').with { it != -1 ? file.name[0..<it] : file.name },
            ext : 'aar'
    ])
}` (includes all libraries in the repositories folder)

`task copyAAR(type: Copy) {
    from('build/outputs/aar')
    into('../../../nfcfriendly/app/libs')
    include(project.name + '-release.aar')
    include('app-debug.aar')
    rename('app-debug.aar', '$MODULE_NAME.aar')
}` (Deploys the module to the framework repositories folder)


3. Replace the `apply plugin: 'com.android.application'` for `apply plugin: 'com.android.application'` on the build.gradle (Module: app) file

4. Copy the .aar file of the modellibrary to your libs folder and build the application

5. Create a new Java Class that implements the NFCFriendlyModule interface

6. Open the NFC Friendly project and edit the file `res/xml/modules.xml`
   4.1. Available nfctypes are "MifareClassic" and "MifareUltraLight"
   4.2. Add your module to the file `<Module name="$NAME_TO_DISPLAY_ON_THE_MENU" path="$COMPLETE_PATH_TO_INIT_MODULE_CLASS" nfctype="$NFC_TYPE"/>`
(example: `<Module name="ISEP" path="pt.visionware.nfcfriendly.ISEP" nfctype="MifareClassic"/>`)

7. Have fun! If there are any doubts please check the example module (ISEP) or contact me 1121588@isep.ipp.pt
