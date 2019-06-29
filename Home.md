Documentation of our work in progress.


# Request Sending

## PROPFIND-Request

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := ''. 
res := client davPropfind: url
		namespaces: #((cs 'http://calendarserver.org/ns/'))
		properties: #('D:displayname' 'cs:getctag' 'D:sync-token'). 
res content.
```

## PROPFIND-Request - Erzeugen eines Query-Objekts

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := ''. 
 
query := DAVPropfindQuery 
		url: url
		namespaces: #((cs 'http://calendarserver.org/ns/'))
		properties: #('cs:getctag').

res := client sendRequest: query.
res content.
```



## Report-Request (GET ALL)

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := ''. 

response := client davReport: url
		namespaces: #((c 'urn:ietf:params:xml:ns:caldav'))
		properties: #('D:getetag' 'c:calendar-data')
		queryType: 'c:calendar-query'
		filters: #(('c:comp-filter' #(('name' 'VCALENDAR')))).

response content.
```

## REPORT-Request - Erzeugen eines Query-Objekts

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := ''. 

query := CalDAVReportQuery
		calendarQueryFromUrl: url
		namespaces: #((c 'urn:ietf:params:xml:ns:caldav'))
		properties: #('D:getetag' 'c:calendar-data')
		filters: #(('c:comp-filter' #(('name' 'VCALENDAR')))).

response := client sendRequest: query.

response content.
```

## Parsing ICCAlendar

```
ICCalendarHandParser parseCalendarString: info
bzw:

parser := ICCalendarHandParser new.
parser stream: info readStream.
parser generator: ICCalendarGenerator new.
parser parse.
parser product
```

## GET SINGLE EVENT 

```
client := WebClient new. 
client username: ''.
client password: ''.
url := ''. "(href of event)" 

query := DAVGetQuery new.
query initializeFromUrl: url.

response := client sendRequest: query.
response content.
```

## EMPTY PROPFIND  (Header Depth: 1 important)

```
client := WebDAVClient new.
client username: ''.
client password: ''.
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 
res := client davPropfind: url namespaces: #() properties: #(). 
res content.
```
## PARSE EMPTY PROPFIND

```
calclient := CalDavClient new.
result := calclient parseEventsInformation: res content.
```

## FETCHING CALENDAR AND EVENTS DATA
```
sabre := SabreCalDavClient new.
sabre username: ''. 
sabre password: ''. 
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 
calData := sabre fetchCalendarDataFrom: url.
eventData := sabre fetchEventsDataFrom: url.
```


## UPDATING EVENTS DATA
```
sabre := SabreCalDavClient new.
sabre username: ''. 
sabre password: ''. 
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 

CalDavClient registerClient: sabre for: url.
calendar := CalDavCalendar new.
calendar url: url asUrl.

res := calendar updateEvents.
```

## REPORT to get all information about event

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.   
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 

response := client davReport: url
				namespaces: #((c 'urn:ietf:params:xml:ns:caldav'))
				properties: #('D:getetag' 'D:getlastmodified'
					'D:getcontentlength''D:getcontenttype')
				queryType: 'c:calendar-query'
				filters: #(('c:comp-filter' #(('name' 'VCALENDAR')))).

response content.
```

## Create and save event locally
```
sabre := SabreCalDavClient new.
sabre username: ''. 
sabre password: ''. 
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 

CalDavClient registerClient: sabre for: url.
calendar := CalDavCalendar new url: url asUrl.

newEvent := calendar newEvent.
calendar addEvent: newEvent.
```

## FOR PRESENTATION

```
__________________________________
CREATE CLIENT

client := SabreCalDavClient new.
client username: username. 
client password: password. 
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff'. 
CalDavClient registerClient: client for: url.



__________________________________________
CREATE AND UPDATE CALENDAR

calendar := CalDavCalendar new url: url asUrl.
calendar updateEvents.
calendar updateCalendar.
event := (calendar events at: 1) serverData.


___________________________________
CREATE EVENT

newEvent := calendar newEvent.
newEvent serverData summary: 'Event Description'.
newEvent serverData 
	start: (DateAndTime year: 2019 month: #June day: 17 hour: 15 minute: 30);
	end: (DateAndTime year: 2019 month: #June day: 17 hour: 17 minute: 0).
calendar addEvent: newEvent.
client saveEventData: newEvent.


_______________________
UPDATE CALENDAR

calendar updateEvents.
```


## CREATING, PUSHING, UPDATING, SAVING AND DELETING OF EVENTS

```
newEvent := calendar createAndPushEventWithSummary: 'Some Event'
	withStartDate:  (DateAndTime year: 2019 month: #June day: 26 hour: 14 minute: 30)
	withEndDate: (DateAndTime year: 2019 month: #June day: 26 hour: 17 minute: 0)
	withRecurrence: ICRecurrenceRule weekly.


newEvent := calendar createAndPushFullDayEventWithSummary: 'Full day event'
	withDate:  (Date year: 2019 month: #June day: 26)
	withRecurrence: ICRecurrenceRule weekly.


_________________________
OVERWRITING ON THE SERVER

newEvent summary: 'Cool Event'.
newEvent save.

_________________________
TAKE LATEST VERSION FROM THE SERVER

newEvent update.

newEvent delete.

```