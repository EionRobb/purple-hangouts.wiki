![logo](https://user-images.githubusercontent.com/1063865/87138135-18131780-c2f2-11ea-9579-3dfbb7d858fb.png)
## Pidgin Instructions
Add a new account in Pidgin (or change your existing XMPP account) to 'Hangouts' in the dropdown box.  The first time you connect your web browser should automatically open and ask you to authenticate with Google.  It will then provide you a code that you need to copy-paste into the popup.

## Bitlbee Instructions
See the [Bitlbee FAQ](Bitlbee-FAQ) for more details


# FAQ

### Why do I get "Please wait a moment" when setting up OAuth?
That means it worked.  Make sure you follow the instructions in [the YouTube video](https://www.youtube.com/watch?v=hlDhp-eNLMU) to get the oauth cookie from the web inspector.

### Why can't my buddies see me online?
Open up https://hangouts.google.com/ and go to the settings screen and turn on "Show when you were last seen online"

### How do I add new buddies to my buddy list?
You'll need to search for them.  From the buddy list, go to Accounts->{Your Hangouts Account}->Search for friends...  then type in their email address or name or whatever

### How can I start a group chat?
Right click the buddy in the buddy list and choose "Initiate Chat".  After that you can invite more people to the group chat with Conversation->Invite...

### How does the buddy list work?
The buddy list is made up of a combination of your most recent conversations and your Google contacts list.  Deleting a buddy from the buddy list should archive the conversation, while deleting a group chat should make you leave it.  You can also leave a group chat with the /leave command

### How does setting status work?
If you set your status to Away, Hangouts won't think you're active so you'll get notified about received messages on other devices.  Setting your status to "Do Not Disturb" is set across all of your devices, so no devices will get notified about any new messages.

### How does other peoples statuses work?
What we get from the server is two flags: Available and Reachable.  ("Available" is the solid green circle you see on the Hangouts webapp.)  We use these two flags to set the status in Pidgin:

* Available and Reachable?  -  Online
* Reachable but not Available?  - Away
* Available but not Reachable?  - Extended Away
* Neither Available nor Reachable?  -  Offline/Invisible


### What does "Un-Googlify URLs" mean?
If someone sends you a webpage link, if they're not on a Google-owned domain, they would normally display as one URL but when you click it would go to a google.com/url webpage instead to be redirected.  If you don't like the URL intercept page you can enable this setting to avoid that behaviour

### Why does the Hangouts prpl show up as an "iOS Device" login?
To connect to the Hangouts api's we need to have 'uberauth' permissions. To get that we have to pretend to be a platform that supports the Hangouts app, which is limited to iOS, Android and Chrome. The Android and Chrome apps both use Google authentication bundled into the platform, which means we can't do an OAuth login, only leaving iOS which can login via the browser.