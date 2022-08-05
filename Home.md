# Welcome to the CalDavClient wiki! 📅

Hey new team! 

Currently this repository contains two different projects. The older CalDavClient is a calendar app that was mainly based on ToolBuilder. Because ToolBuilder lacked flexibility we were asked to create a new, morphic-based calendar app. This has come to be the SCM (Squeak CAlendar Morphic) Project now, which is based on Morphic and only uses ToolBuilder for certain dialog windows. You can find information about both projects in the sections below. The Issues were tagged accordingly as well.
## CalDav
### This wiki is a good place to start if you want to...  
* find out [what](https://github.com/hpi-swa-teaching/CalDavClient/wiki/How-we-work) worked for us in terms of workflow and coding standards  

* get familiar with the [project](https://github.com/hpi-swa-teaching/CalDavClient/wiki/Architecture)

* find a [link](https://drive.google.com/file/d/1f-_sKeQY8gK2BAvCQBM_BX1_ivDoRJ4N/view?usp=sharing) to our presentation slides 

## SCM
Some more detailed information, from devs to devs:

* Dialogs for creating / editing events have basic validation. For example, they won't allow a user to save an event that ends before it starts. We also have validation directly on the input fields (hour between 0 and 23, minute between 0 and 59 and so on). For the day input field we generically limit the possible user input to be between 1 and 31. We are aware that this is not accurate for every month but thought it could cause weird issues that make it annoying for the user to switch between months. Also, some meaningful restrictions here made more sense to us than no restriction at all (there is no 235214th day).

* `SCMCalendarRepository get` returns an image-wide singleton. The very first time a Squeak image is started, we tell Squeak that it can find the repository with the key #SCMGlobalCalendarRepository.

* While the user can add, edit and delete events, calendars can only be created and not deleted again. Even deleting the STON files in .../Contents/Resources/SCM/calendars/ won't delete them because calendars survive with the singleton. This is intentional. We didn't get to creating an option for the user to delete calendars and weren't sure how the UI would best look for it. As a workaround for now, you can delete all calendars by running `SCMCalendarRepository get reset`.

* We use some mock classes for testing. Specifically, we mock App, CalendarRepository and Calendar. Be aware that all tests should use SCMMockXYZ instead of SCMXYZ if available. Otherwise, tests might mess with the calendar repository singleton.

***

If the wiki left any questions unanswered, feel free to reach out to us via e-mail.


