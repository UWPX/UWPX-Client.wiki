Because I received multiple questions regarding PUSH support for UWPX I've decided to create this page to clarify  the current state of PUSH:

### First of all: PUSH is currently not working!

## How do PUSH notifications work on UWP?
There are three types of push channels that can be used to send notifications to an UWP app:
* [Primary Channel](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) - For pushing toasts while the App is running
* [Secondary tile channel](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) - To update the App tile
* [Alternate channel](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) - For allowing a separate server to send PUSH messages to the App

To send PUSH via the [Primary Channels](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) once a new message arrives there has to be a [Background Task](https://docs.microsoft.com/en-us/windows/uwp/launch-resume/support-your-app-with-background-tasks) running which receives the raw XMPP via TCP and then parse it. Because there are quiet strict limitations on how much resources(CPU time/RAM usage/number of parallel tasks) an App can use in [Background Tasks](https://docs.microsoft.com/en-us/windows/uwp/launch-resume/support-your-app-with-background-tasks), to prevent heavy battery drain, [Primary Channels](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) are probably not the way to go here.

[Secondary tile channels](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) are also no option because they are only for updating the App tile.

[Alternate channels](https://docs.microsoft.com/en-us/uwp/api/windows.networking.pushnotifications.pushnotificationchannelmanagerforuser#Methods_) are probably the way to go. They allow an **EXTERNAL** server in combination with [XEP-0357: Push Notifications](https://xmpp.org/extensions/xep-0357.html) to send PUSH messages to the App.
The [client side](https://github.com/UWPX/UWPX-Client/tree/Push-Support) is in place, but the [server side](https://github.com/UWPX/UWPX-Push-Server) is still far from being done. [KingKili](https://github.com/KingKili) started working on the [UWPX-Push-Server](https://github.com/UWPX/UWPX-Push-Server) but unfortunately he currently has not enough spare time to work on it any more.

## Will Microsoft be able to read my PUSH messages?
Well, we plan to encrypt the messages that get send from the PUSH server to the client App **if the Microsoft PUSH policy allows it**, else we plane to send just generic messages like "Somebody send you a message!" so you then have to open the App to view the actual new message.

## So when can I expect PUSH to work?
Don't know it depends on when the PUSH server is done.

## Will it be possible to use my "own" PUSH server?
Yes, definitely, you will be able to clone the repo over on [UWPX-Push-Server](https://github.com/UWPX/UWPX-Push-Server) and tell the App to use your own instance.