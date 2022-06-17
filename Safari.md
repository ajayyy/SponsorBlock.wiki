This works on both iOS and macOS

## App Store (Paid)

[Download here](https://apps.apple.com/ca/app/sponsorblock-for-youtube/id1573461917)

Source code: https://github.com/ajayyy/SponsorBlockSafari

## Build it yourself (Free)

Prerequisite: Install Xcode

1. Either download `SafariExtension.zip` from [the latest release](https://github.com/ajayyy/SponsorBlock/releases/latest) or follow the [build instructions](https://github.com/ajayyy/SponsorBlock#building) for Chrome in the readme.

2. [Convert the extension to a MacOS app](https://developer.apple.com/documentation/safariservices/safari_web_extensions/converting_a_web_extension_for_safari) using:

```bash
xcrun safari-web-extension-converter /path/to/extension
```

3. Click run in the top of Xcode

![image](https://user-images.githubusercontent.com/12688112/123013186-bc6e5c80-d391-11eb-8ddc-5fec61cc2975.png)

4. [Configure Safari in macOS to Run Unsigned Extensions](https://developer.apple.com/documentation/safariservices/safari_web_extensions/running_your_safari_web_extension#see-also)

To develop without a certificate, tell Safari to load unsigned extensions using the Develop menu. To enable the Develop menu in Safari:
- Choose Safari > Preferences.
- Select the Advanced tab.
- Check the “Show Develop menu in menu bar” option.
- Then, choose Develop > Allow Unsigned Extensions. The Allow Unsigned Extensions setting is reset when you quit Safari; set it again the next time you launch Safari.

![image](https://user-images.githubusercontent.com/12688112/123013258-e0ca3900-d391-11eb-9ab2-4a6a932ec89a.png)

5. Now enable the extension
- Choose Safari > Preferences.
- Select the Extensions tab. This tab shows the localized description, display name, and version number for the selected Safari App Extension. It also provides more information about the permissions claimed by the extension.
- Find your new extension in the list on the left, and enable it by selecting the checkbox.


## Publishing

** You do not need to follow these steps to build it yourself, these are here for me or anyone else publishing to the AppStore **

1. Set Bundle identifier, version number, and build number for both targets (extension one must be different)
![image](https://user-images.githubusercontent.com/12688112/123026934-0283ea00-d3ab-11eb-8a07-8b2536abb9e2.png)
2. Set App category in main target
3. Edit `extensionBundleIdentifier` to the extension package name.
