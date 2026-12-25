# NovaProfiles

![NovaProfiles](docs/cover.png)

**One phone. Separate profiles, clones and app control.**

NovaProfiles turns one Android phone into separate spaces you switch
between with one tap — each profile has its own home screen, apps,
accounts, files and wallpaper, like carrying a second phone. It also
clones apps, locks them, hides them, and removes the ones that refuse
to go.

Built and used daily on a Galaxy A56 (One UI). Free.

## Download

**[NovaProfiles-v0.9.2.apk](https://github.com/ola1de/novaprofiles/releases/download/v0.9.2/NovaProfiles-v0.9.2.apk)**
(17 MB, Android)

SHA-256: `860b7ec40503236a68684641805cb7c82dddfde96ffef9e7b1238a8f6348acd0`

Also on the [releases page](https://github.com/ola1de/novaprofiles/releases)
and at [olawande.name.ng/p/free-tools.html](https://www.olawande.name.ng/p/free-tools.html).

## What it does

- **Real profiles** — create separate whole-phone profiles and switch
  between them in one tap (or from the Quick Settings tile). Delete a
  profile from its card when you are done with it. NovaProfiles can
  also return you to your profile after a reboot.
- **Clone apps, two ways** — into a separate Clone Space, or a second
  copy in the same profile beside the original, so you can run two
  accounts of the same app. Clone updates are detected for you.
- **Remove Apps** — every installed app in one searchable list with a
  clear Remove button. System apps are removed for your profile only
  and can be restored; core system apps stay protected.
- **App Lock** — PIN or fingerprint gate that opens straight into the
  locked app, with Back, Home and Recents sealed against bypass.
- **Hide Apps** — hide apps from the launcher, verified, with unhide.
- **App Guard** — finds hidden device-admin and accessibility apps
  that will not uninstall normally, and walks you through removing
  them safely.
- **Installment Lock Doctor** — if a fully paid phone still locks
  itself, this diagnoses which lock is responsible and explains the
  legitimate release route for your brand.

## Install

1. Download the APK above and tap it to install. Android will ask you
   to allow installs from your browser or file manager — that is
   normal for apps installed outside the Play Store.
2. Open NovaProfiles and follow the one-time setup: it starts its
   built-in engine and asks you to pair once through Wireless
   debugging (the app guides you tap by tap). No second app to
   install, and no root.
3. Create a profile, clone an app, or open **Remove Apps** from the
   home screen.

If Android shows a restricted-settings block when you enable the App
Lock accessibility service, open **Settings → Apps → NovaProfiles →
⋮ → Allow restricted settings** for this one app, then try again.
That block appears for every sideloaded app that uses accessibility;
it is not a malware detection.

## Honest limits

- The one-time engine pairing step is required by Android; after a
  reboot the engine may need a quick restart from inside the app.
- Some apps refuse to run in a second space (banking and
  device-admin apps especially). NovaProfiles labels those plainly
  instead of forcing them.
- Same-profile clones are re-signed copies, so apps that check their
  own signature or use Play Integrity may refuse to run as clones,
  and Google/Firebase sign-in or push may not work inside a clone.
  Clone accounts start fresh.
- Phones enrolled in a provider lock (for example Samsung Knox Guard
  or a device-owner installment lock) can only be released by the
  provider. The Lock Doctor explains your options; NovaProfiles does
  not bypass provider locks.
- Force-stopping or uninstalling NovaProfiles itself defeats App
  Lock, as with any app lock that is not part of the system.

## Credits and licence

Built by Omotoso Omotayo Olawande — github.com/ola1de

For Coffee (BTC): bc1qylg5s8eta989ltn6ggyvrqfk0ptjztv3h5q3ty

For Coffee (ETH/BNB): 0x158Fe4B4e1d0F456586fcFE4D2F1a7e64aF50185

NovaProfiles embeds the open-source Shizuku engine (thedjchi fork):
manager and server under the Apache License 2.0, Shizuku API under
the MIT License. Full licence texts are in the app's About screen.
