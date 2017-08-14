## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[Users would activate the app on a night out/while in a situation they didn't completely trust and it would check in on them every half an hour with push notifications, and if they didn't respond to one, another would be sent immediately after, and if this wasn't responded to, a predetermined list of contacts would be alerted and sent the location of the user. It would also enable users to speed dial or speed text individuals or groups of people and report things (threatening person, drunk person, feel unsafe, fight, etc.) to other users.]

#### Audience
[This app is mostly targeted at women in college but also those older and younger than college age. Users would activate the app mostly at night in party settings and deactivate it with a passcode/fingerprint once they were somewhere they completely trusted.]

#### Experience
[A user will activate the app as they are heading to a party or getting ready for a night out, and after activation they will simply slide the push notification and input their passcode/fingerprint. If they are unable to respond to two notifications in a row (the second of which will make noise even if the phone is on silent or do not disturb) the app will assume they are in a potentially dangerous situation (either by drinking or worst case by being drugged by someone else) and the user's phone will text predetermined contacts and ask them to try and get into contact with the user. The user will then get texts and calls from their friends and family and if one member gets into contact, they can alert the others through the app that the user is safe. If the user is legitimately safe and able to continue responding to notifications, the night will go on as before, but if the user is unable to be contacted, contacts can go directly to the user's location or contact campus security/police. If the user is responding to check-in's consistently, when their night ends and they are home/somewhere they trust completely they will deactivate the app by going into it and putting in their passcode/fingerprint.]

[Back to top ^](#)

---

### Technical

#### Screens
* [The first time you open the app, you will have to input information: your name, which contacts you want notified. After opening the app for the first time/after you have inputted the original information, you will get to a page with button to activate and a button to go to settings (where you can change contacts or create groups to text once in the activated mode). Once activated, you will have one screen with the buttons "Alert", "Call", "Text", and "Deactivate". Alert will send out an immediate alert to all of your predetermined contacts and it will create a little pop-up telling you it has done this. "Call" will bring you to a screen where you can scroll through your contacts as huge buttons with large pictures. "Text" will bring you to the same screen as call, but after you pick the individual/group you will choose from several options to include in the text like  “safe”, “friend not safe”, “drunk”, etc., or a custom message. If you press "Deactivate", it will ask for your passcode/fingerprint, and if you're sure you want to deactivate, and if you press "Yes", it will be deactivated and you will go back to your Activate screen.]

#### External services
* [It will need access to contacts, texts, and calls. Also, an additional feature I want to add is that users can report things (threatening person, drunk person, feel unsafe, fight, etc.) on a map, so this will need an API to a map that can be edited to include reports by people, which would expire in a day and would display the time they were reported. Also Core Data will be necessary to save the information of the current user, and if I decide to implement the feature that would report things, I would need to use Firebase.]

#### Views, View Controllers, and other Classes
* Views
  * [PersonalInfo, Activation View, Settings View (a Tab Bar View), View to chose an action once in Activation Mode, a view for each of the action options (call, text)]
* View Controllers
  * [PersonalInfoViewController, ActivateViewController, ActionViewController, CallViewController, TextViewController, SettingsViewController]
* Other Classes
  * [A user class]

#### Data models
* [list all Firebase data models your app will need - the MVP won't be using Firebase]

[Back to top ^](#)

---

### MVP Milestones
[The MVP would be a very simple system in which you could open the app, select contacts, and then have the app check in on you, and if you don't respond to the check-ins, those contacts would be sent an alert.]

#### Week 1
_planning your app_
* [goals for the week - creating the basic layout - all of the views and buttons]
  * [day #1 - plan out the project, create PersonalInfo and figure out how to have the app access contacts and save into the Person class.]
  * [day #2 - Import contacts into the Person class, Create Home View (activate button and settings button), Make Settings View (buttons to add/edit contacts, change time intervals, passcode)]
  * [day #3 - segues to the subsequent call and text views - Create table views on the call and text views & subsequent view for the text path (also with a table view)]
  * [day #4 - call and text from the app]
  * [day #5 - show location & share location with the display share sheet]


#### Week 2
_finishing a usable build_
* [goals for the week: Core Data and have location been sent in a text & make UI easier to use]
* [day #1 - have location be sent in a text. Option to share location with the person you just called/texted]
* [day #2 - make UI more intuitive & add animations to the next buttons you need to press.]
* [day #3 & day #4 - Core Data - login screen - start on home screen after logged in - fingerprint]
* [day #5 - start Activation Mode, get developer license]

#### Week 3
* [goals for the week - Activation Mode, push notifications, Settings]
* [day #1-3 - create activation mode & push notifications - have the app start on the Action View Controller when in Activated Mode]
* [day #4 - ability to check in straight from the lock screen with passcode/fingerprint]
* [day #5 - Settings - actually be able to change phone numbers & interval of check-ins, etc.]


#### Week 4
* [goals for the week, should be finishing all core features - finish settings, start making the User interface + user on-boarding more intuitive]
* [day #1 - add a "time last checked in" to the activated view controller - have the user check in with their fingerprint, fix deactivation view controller]
* [day #2 - change share sheet for sharing location to a table view of contacts, create groups of contacts to display in the text table view controller so you can send texts to group chats]
* [day #3-5 - User interface and user on-boarding - add animations and make the UI prettier in general, add scrolling to views with lots of information]

#### Week 5
_starting the polish_
* [goals for the week - finalizing the UI]
* [day #1 - color scheme, polish UI, user on-boarding]
* [day #2 - ship app!]
* [day #3-5 - who knows]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)