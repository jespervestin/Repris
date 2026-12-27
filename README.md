# Repris

**Local meeting transcription for Windows, in Swedish, Norwegian and English.**

Repris records your meetings and turns them into text on your own computer. No account, no bot that joins the call, and no sound or text sent to the cloud.

**[Download Repris](https://github.com/jespervestin/Repris/releases)** · [Install](#install) · [På svenska](#på-svenska) · [På norsk](#på-norsk)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/meeting-dark.png">
  <img alt="A meeting in Repris, with a list of meetings to the left and the text of the meeting to the right" src="images/meeting-light.png">
</picture>

## What it does

- **Starts by itself.** Repris notices when a Teams meeting starts and stops. In Discord and other apps it asks first.
- **Handles mixed languages.** Swedish, Norwegian and English in the same meeting, without choosing a language.
- **Shows who said what.** Your microphone is *Me* and the others are *Them*. It can also tell the others apart, and you can give them names.
- **Finds it again.** Search all your meetings, or follow one subject through all of them.
- **Takes your files too.** Drop in an audio or video file and get the text.
- **Works with any AI.** Copy the text together with a prompt and paste it where you like.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/search-dark.png">
  <img alt="A search for the word budget, with the meetings that mention it" src="images/search-light.png">
</picture>

## Private by design

- The speech models run on your computer. Everything works without internet.
- Audio is deleted after 7 days. You can change that.
- The text is saved as plain Markdown files in a folder that you own.
- The only thing that uses the internet is the check for a new version. It is off until you turn it on or press the button.

## Install

You need 64-bit Windows and about 4 GB of free space during the installation.

1. Go to [Releases](https://github.com/jespervestin/Repris/releases) and download the big file, `Repris-X.Y.Z.zip`. It is about 1.7 GB, because the speech models are included. If the newest version does not have it, take it from the version before.
2. Unzip all of it, open the folder and start `Repris.exe`.
3. Press **Install**. You do not need to be an administrator.

Windows may warn you the first time, because the app is not signed.

**To update:** open **Settings**, go to **Updates** and press **Check now**. You do not need to download the files that end with `-update.zip` yourself.

## Before you record

Tell the others in the meeting, and follow the law and the rules at your workplace.

## På svenska

Repris gör text av dina möten, direkt på din egen dator. Appen märker själv när ett Teams-möte börjar och slutar, och klarar svenska, norska och engelska i samma möte. Inget ljud och ingen text skickas till molnet. Ljudet raderas efter 7 dagar och texten sparas som vanliga filer hos dig. Själva appen är på engelska.

## På norsk

Repris gjør møtene dine om til tekst, direkte på din egen datamaskin. Appen merker selv når et Teams-møte starter og slutter, og klarer norsk, svensk og engelsk i samme møte. Ingen lyd og ingen tekst sendes til skyen. Selve appen er på engelsk.

## Questions and problems

Write in [Issues](https://github.com/jespervestin/Repris/issues). Do not paste text from your meetings there, everyone can read it.

## Licenses

Made by Jesper Vestin. The speech models and some other parts were made by others, see the [licenses](licenses).
