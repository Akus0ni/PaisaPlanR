# PaisaPlan privacy policy

25 December 2026

PaisaPlan is a personal money app for Android, Windows and iPhone, made by AkuS0ni. In short: what you
write in it stays on your own device, and the maker of the app never receives any of it.

## What the app keeps, and where

Everything you enter, such as income, expenses, accounts, investments and notes, is saved in a file on
your own device. There is no PaisaPlan account and no PaisaPlan server. The app has no ads and no
analytics.

The app also keeps a log on your device to help find faults. It never contains amounts, notes or category
names, and it leaves your device only if you send it to somebody yourself.

The app does not read your messages. Version 3.1.0 could read bank SMS if you switched that on, and what it
read stayed on the device.

## Google Drive sync

This is off until you turn it on. It keeps the same data on all your phones, through your own Google Drive.
When it is on:

- **What the app can reach.** It asks Google for one permission, `drive.file`. With it the app can see and
  change only the files it made itself. It cannot see anything else in your Drive.
- **What it does with that.** It keeps one file with your PaisaPlan data in a folder called "PaisaPlan" in
  your own Google Drive. Each phone you connect writes its changes into that file, and reads it when the app
  is opened, every few seconds while it is open, and after something was written. The app also keeps older
  daily copies there, and removes its own old ones.
- **The name of your phone.** The files say which phones wrote them, such as "Pixel 10", so that the app can
  tell you where a change came from.
- **Your Google address.** The app reads the address of the account you chose, to show you which one is
  connected. It is kept only on your device.
- **Your permission.** What Google gives the app to use your Drive stays on your device.
- **Who receives your data.** Nobody but you. It goes straight from your device to your own Google Drive, and
  from there to your other devices. It is not sent to the maker of the app, sold, shared, or used for
  advertising.

The files are not separately locked. Anybody who can open your Google account can open them.

Version 3.2.0 called this Google Drive backup. It kept a file for each phone, and read one back only when
you asked.

PaisaPlan's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## How to stop it, and how to delete your data

- **Everything on one device:** Settings → "Sab data mitao" deletes all of your data from that device, and
  disconnects Google Drive there. What is in the Drive, and on your other devices, stays.
- **In the app:** Settings → Google Drive sync → "Google Drive hatao" stops it on that device. What is in the
  Drive, and on your other devices, stays.
- **In Google Drive:** delete the "PaisaPlan" folder.
- **In your Google account:** remove PaisaPlan at
  [myaccount.google.com/connections](https://myaccount.google.com/connections).
- **On your device:** uninstalling the app deletes its data on a phone. On Windows the data stays until you
  delete it yourself.

"Backup banao" makes a file and hands it to you. Where it goes from there is your choice.

## Changes

If this policy changes, the new one is posted here with a new date.

## Questions

Ask at [github.com/Akus0ni/PaisaPlanR/issues](https://github.com/Akus0ni/PaisaPlanR/issues).
