<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/motovoice/app">
    <img src="assets/icon.png" alt="Logo" width="90" height="90">
  </a>

<h2 align="center">MotoVoice App</h2>

  <p align="center">
    A simple voice communication app for motorcycle intercoms.
    <br />
    <br />
    <p>      
      <a href='https://github.com/motovoice/app/releases/latest'>
        <img alt='Get it for Android' src='assets/android.svg' height="60"/>
      </a>
      <a href="https://apps.apple.com/de/app/motovoice/id6775539207">
          <img alt="Get it on the App Store" src="assets/app_store.svg" height="60">
      </a>
    </p>
    <a href="https://github.com/motovoice/app/issues">Report a bug</a>
  </p>
</div>


## Disclaimer
This is a free non-profit hobby project.

**Don't actively use the app/phone while driving. Ride safe!**

<!-- ABOUT THE PROJECT -->

## About The Project
MotoVoice brings voice communication over IP to every intercom or headset.
Create a voice channel and invite your friends via QR-Code or link.
A voice channel is valid for 24 hours. After this, the channel gets automatically deleted.

## Reason behind the project
I ride motorcycles in my free time and was connecting with friends via bluetooth intercoms while doing so. But I was not satisfied with the audio quality and the range of the intercoms. Also if people have different intercoms like Sena/Cardo..., there were always problems. So I decided to build an IP based solution which is easy to use and works with all intercoms/headsets.

## Server
You can use the demo server `compute1.motovoice.app`, but I recommend setting up your own server for better availability.
The code and instructions are available [here](https://github.com/motovoice/server)

## Benefits
These are the main benefits to direct bluetooth intercom connections:

- Better voice quality
- Nearly unlimited participants (depends on the server)
- Unlimited range
- Encrypted traffic to the server
- Interoperability, it doesn't matter if you use SENA, Cardo and so on
- Faster reconnect on connection loss
- Channel overview of participants

## Tradeoffs
There are a few tradeoffs in comparison to direct bluetooth intercom connections:

- Phone required
- [Server](https://github.com/motovoice/server) required
- You need an internet connection, if mobile data is interrupted (e.g. in a tunnel) the app tries to reconnect
- Possibly a little bit higher voice latency depending on the server location

## Installation

### iOS
- The app is available in the [App Store](https://apps.apple.com/de/app/motovoice/id6775539207)

### Android
- Due to changes by Google to the Play Store [tester requirements](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en), the app is only available as APK [here](https://github.com/motovoice/app/releases/latest)
- You can also use [Obtainium](https://obtainium.imranr.dev/) for installing and keeping MotoVoice up to date

## Languages
The app is currently available in German and English.

## Contribution
I'm open to any suggestions, but when it comes to new features, I want to keep the app as simple as possible and focus on its core functions.

## This project uses AI-assisted development tools

### Oversight
Human and AI co-author decisions; human reviews all output.


<!-- LICENSE -->

## License

Distributed under the AGPL-3.0 license. See `LICENSE` for more information.


Helmet Icon: [Flaticon](https://www.flaticon.com/free-icons/helmet)

Voice Icon: [Flaticon](https://www.flaticon.com/free-icons/voice-message)
