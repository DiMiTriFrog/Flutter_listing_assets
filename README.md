## ❤️ Did this make your day a little easier? :)

If you enjoyed this project, you can buy me dinner. It would mean a lot to me!

**[🍽️ Buy me dinner](https://donate.stripe.com/cNi5kE88O4sna6Y6GUasg00)** · [💛 Donate with crypto](https://github.com/DiMiTriFrog/Flutter_listing_assets/blob/master/.github/DONATE.md#crypto)

<br>

✨ **Únete a nuestra comunidad:**

- **Canal de Telegram:** [@notradesnogains](https://t.me/notradesnogains)
- **Visita nuestra web:** [notradesnogains.com](https://notradesnogains.com)


# Flutter_listing_assets
<h1>Flutter - Listing files in assets dynamically</h1>

With this code you will get list of files in assets with Dart code for Flutter.

First you need to configure your pubspec.yaml file with assets.

For this resources ->

<img width="289px" height="143px"  src="https://github.com/DiMiTriFrog/Flutter_listing_assets/blob/master/res/capt.png?raw=true"/>

The pubspec.yaml ->

<img width="218px" height="71px"  src="https://raw.githubusercontent.com/DiMiTriFrog/Flutter_listing_assets/master/res/pub.png"/>

You should read de file AssetManifest.json (contains path of all assets files include in pubspec.yaml) 
and filter the text.

    var assetsFile = await DefaultAssetBundle.of(context).loadString('AssetManifest.json');
    final Map<String, dynamic> manifestMap = json.decode(assetsFile);
    
    
For example for filter the .jpg ->

    List<String> listMp3 =
        manifestMap.keys.where((String key) => key.contains('.mp3')).toList();
    
    
The return -> [assets/perfect_squat.jpg, assets/slav_boss.jpg]


This repository has an example of how load from assets the list files and load the
existing images.
You have the code in main.dart and the resources in assets/.

Android example:

<img width="316px" height="672px" src="https://raw.githubusercontent.com/DiMiTriFrog/Flutter_listing_assets/master/res/screenshot.png"/>

Using in apps I make for strattonapps.com
