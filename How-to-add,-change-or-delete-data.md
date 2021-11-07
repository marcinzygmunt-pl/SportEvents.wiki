# ADD
For adding/changing user you should send JSON formatted data request with 
POST for input and PUT for change

Request POST/PUT template for **PLAYER** user
```
{
    "userPassword":"userpassword",
    "userLogin":"user login",
    "userEmail": "use remail",
    "userCity": "user city",
    "userStreet": "player street",
    "userCountry": "player country",
    "userZipCode": "player zipcode",
    "playerFirstName": "player name",
    "playerLastName": "player last name",
    "playerDOB": "player date of birth (YYYY-MM-DD)",
    "playerTeamName": "player team name",
    "playerWeight": "player weight (double)",
    "playerAdditionalInfo": "some addtional info",
    "playerLicence": "licence number",
    "playerPhone": "player phone"
}
```
Request template for **Organizer** user
```
{
    "userPassword":"userpassword",
    "userLogin":"user login",
    "userEmail": "use remail",
    "userCity": "user city",
    "userStreet": "organizer street",
    "userCountry": "organizer country",
    "userZipCode": "organizer zipcode",
    "orgnanizerName": "organizer name",
}
```
### Add subscriptions from player
***{url_addres}/events/{userId}/subscription***

Request POST template for **Add Subscription**
```
{
"eventId":"event ID"
}
```
### Remove subscriptions from player
***{url_addres}/events/{userId}/subscription***

Request DELETE template for **Remove Subscription**
```
{
"eventId":"event ID for subscription"
}
```

### Add events from organizer
***{url_addres}/events/{userId}/event***

Request POST template for **Add Event**
```
{
"eventId":"event ID for subscription"
}
```
### Remove events from organizer
***{url_addres}/events/{userId}/event***

***ALL SUBSCRIPTIONS MUST BE REMOVED BEFORE REMOVE EVENT***

Request DELETE template for **Remove Event**
```
{
"eventId":"event ID"
}