![Klassendiagramm](https://user-images.githubusercontent.com/82374600/117995956-06e7cc80-b342-11eb-92f8-36c2404804cb.png)

(Diagram by 2018 SWT Calendar Team)

## Additional information on classes 

### CALCalendar 
* event are stored in a file for every calendar (Resources/CALDAV/calendars)

### CALDatePicker
* Opens by pressing the Pick Begin/End Date button in event editor 
* Communication between CALDatePicker and CALEventDialog about changed dates (→ date picked displayed in editor) 

### CALEventDialog 
* Click on + → New Event → CALAddEventDialog 
* Click on existing event → Edit Event → CALEditEventDialog 

### CALApp
* the central class of the application
* is used to manage the different calendars and events
* is used to switch between views
* use CALApp open to open the calendar app 





