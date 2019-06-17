Documentation of our work in progress.


# Request Sending

## Propfind-Request

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 
res := client davPropfind: url namespaces: #((cs 'http://calendarserver.org/ns/')) properties: #('D:displayname' 'cs:getctag' 'D:sync-token'). 
res content.
```

## Propfind-Request Full

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 
 
query := DAVPropFindQuery new.
query initializeFromUrl: url;
	namespaces: #((cs 'http://calendarserver.org/ns/'));
	properties: #('cs:getctag').

client initializeFromUrl: url.
res := client sendRequest: query.
res content.
```



## Report-Request (GET ALL)

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 

query := CalDAVReportQuery
	url: url
	namespaces: #((c 'urn:ietf:params:xml:ns:caldav'))
	properties: #('D:getetag' 'c:calendar-data')
	queryType: 'c:calendar-query'
	filters: #(('c:comp-filter' #(('name' 'VCALENDAR')))).

client initializeFromUrl: url.
response := client sendRequest: query.

response content
```

Alternativ:

```
client := WebDAVClient new. 
client username: ''. 
client password: ''.  
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 

query := CalDAVReportQuery
	calendarQueryFromUrl: url
	namespaces: #((c 'urn:ietf:params:xml:ns:caldav'))
	properties: #('D:getetag' 'c:calendar-data')
	filters: #(('c:comp-filter' #(('name' 'VCALENDAR')))).

client initializeFromUrl: url.
response := client sendRequest: query.

response content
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

## GET SINGE EVENT 

```
client := WebClient new. 
client username: ''.
client password: ''.
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/111111111111.ics'. 

client initializeFromUrl: url.
res := client httpGet: url.
res content.
```

## EMPTY PROPFIND  (Header Depth: 1 important)

```
client := WebDAVClient new.
client username: ''.
client password: ''.
url := 'https://owncloud.hpi.de/remote.php/dav/calendars/josafat-mattias.burm/swt_shared_by_hendrik.patzlaff/'. 
res := client davPropfind: url namespaces: #() properties: #(). 
"res content."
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
 
query := CalDAVReportQuery new.
query queryType: 'c:calendar-query'.
query initializeFromUrl: url.
query properties: #('D:getetag' 'D:getlastmodified' 'D:getcontentlength' 'D:getcontenttype').
query namespaces: #((c 'urn:ietf:params:xml:ns:caldav')).
	
filter := Filter new.
filter type: 'c:comp-filter'.
filter attributes: #(('name' 'VCALENDAR')).
query filters: (OrderedCollection new add: filter; yourself).
query createXmlBody.

client initializeFromUrl: url.
response := client sendRequest: query.

response content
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
sabre saveEventData: newEvent.


_______________________
UPDATE CALENDAR

calendar updateEvents.
```
