The most current version of the SCM project can be found on the develop branch.

## Workflow and Coding Standards
In determining workflow and coding standards for our project we were very much inspired by the last groups [How To Page](https://github.com/hpi-swa-teaching/CalDavClient/wiki/How-to-CalDav), so reading that might help you as well! We came to use the Coding Standards of the CalDav group extended by a few additional rules:

### CalDav Coding Standards
* Instance variables should be named after their expected class
* Methods should never end with a dot
* Leave spaces between method and arguments
* Leave spaces after return operator ^
* Leave spaces before and after := and @
* Leave an empty line after declaration of temporary variables
* Leave an empty line after method name and arguments
* Indents after idioms learned in SWA
### Additional Coding Standards
* for parameter names use the most specific expected class/datatype (e.g. aNumber/aSCMEventMorph instead of anObject/aParameter)
* do not write class comments in the first person point of view
* use one space before/after | when declaring local variables
* use one tab for indentation except for cascades after a return statement. Use two tabs here. Otherwise it does not look indented at all.

## Further Technical Details

* Dialogs for creating / editing events have basic validation. For example, they won't allow a user to save an event that ends before it starts. We also have validation directly on the input fields (hour between 0 and 23, minute between 0 and 59 and so on). For the day input field we generically limit the possible user input to be between 1 and 31. We are aware that this is not accurate for every month but thought it could cause weird issues that make it annoying for the user to switch between months. Also, some meaningful restrictions here made more sense to us than no restriction at all (there is no 235214th day).

* `SCMCalendarRepository get` returns an image-wide singleton. The very first time a Squeak image is started, we tell Squeak that it can find the repository with the key #SCMGlobalCalendarRepository.

* While the user can add, edit and delete events, calendars can only be created and not deleted again. Even deleting the STON files in .../Contents/Resources/SCM/calendars/ won't delete them because calendars survive with the singleton. This is intentional. We didn't get to creating an option for the user to delete calendars and weren't sure how the UI would best look for it. As a workaround for now, you can delete all calendars by running `SCMCalendarRepository get reset`.

* We use some mock classes for testing. Specifically, we mock App, CalendarRepository and Calendar. Be aware that all tests should use SCMMockXYZ instead of SCMXYZ if available. Otherwise, tests might mess with the calendar repository singleton.
