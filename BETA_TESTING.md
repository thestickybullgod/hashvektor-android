# HashVektor for Android beta testing checklist

Thanks for helping test HashVektor: Hash & Checksum for Android before its public release on Google Play. You don't
need to be a developer or security expert, and every phone helps: different phone makers and Android versions catch
problems that don't show up on my own test devices.

Copy this checklist into your feedback post, or just tick off what you tried. Please test with your own ordinary
files, never with anything sensitive you'd mind describing in a public post.

## Before you start

- [ ] You asked to join, by replying to
      [Beta testers wanted](https://github.com/thestickybullgod/hashvektor-android/discussions/5) or emailing
      [support@planetarchives.org](mailto:support@planetarchives.org)
- [ ] You opted in to the Google Play closed test with the link you were sent
- [ ] You installed HashVektor from **Google Play's test track**

## Hashing

- [ ] Hash a file with **SHA-256**, then with **SHA-1**, **MD5** and **CRC32**
- [ ] Hash some typed or pasted **text**
- [ ] Hash a large file (a video or a disk image) and note how long it takes
- [ ] Open a file in HashVektor from another app with **Share** or **Open with**
- [ ] Show a hash as a **QR code**

## Comparing and verifying

- [ ] Paste a published hash (for example from a download page) and **compare** it with your file's hash
- [ ] Change one character of the pasted hash: the character-level difference is shown
- [ ] **Save** a finished result as a checksum file
- [ ] **Verify** that checksum file against the original files
- [ ] **Create** a checksum list for several files, then verify it
- [ ] **Cross-check** two checksum lists
- [ ] If you have them, check an **HMAC-SHA256** or **HMAC-SHA512** list

## App signatures

- [ ] Check the **signing certificate** of an installed app
- [ ] Check the signing certificate of an **APK** file

## Look and feel

- [ ] Switch between **light** and **dark** themes
- [ ] On Android 12 or newer, check how it looks with your **Material You** colours
- [ ] Rotate the phone, and try a larger font size in Android's settings
- [ ] Anything that was unclear, hard to find, or cut off on screen

## Sending feedback

Post in [Q&A](https://github.com/thestickybullgod/hashvektor-android/discussions/categories/q-a), one problem per
post, or reply in [Beta testers wanted](https://github.com/thestickybullgod/hashvektor-android/discussions/5).
Include:

- HashVektor version
- Phone model and Android version
- What happened, what you expected, and the steps to get there
- Screenshots, with personal details and file names you'd rather keep private removed

Feature ideas go in [Ideas](https://github.com/thestickybullgod/hashvektor-android/discussions/categories/ideas).
Prefer email? Write to [support@planetarchives.org](mailto:support@planetarchives.org). Security problems go
privately, as described in [SECURITY.md](SECURITY.md).

---

Made by [Planet Archives](https://www.planetarchives.org/)
