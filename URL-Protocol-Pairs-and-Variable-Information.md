# Events:
GET '/events'
* JSON/Variables: None
* Functionality/Return: Object containing a maximum of 200 public events sorted by event date

GET '/events/user/:id'
* JSON/Variables: Desired user ID URL parameter
* Functionality/Return: Public events where that user is the host, sorted by event date, and limited to 200

POST '/events/me'
* JSON/Variables: session_token
* Functionality/Return: All events by the current logged user, ordered by event date and limited to 200

GET '/events/:id'
* JSON/Variables: Desired event ID URL parameter, session_token
* Functionality/Return: Currently returns all data about a specified event ID regardless of invitation status. In future, will return an allotted amount of event data based on RSVP stage.

POST '/events'
* JSON/Variables: session_token, int public (0,1), String name, String category, String description, DateTime start_time, DateTime end_time
* Functionality/Return: 

$app->put('/events/:id', 'updateEvent');
$app->delete('/events/:id', 'deleteEvent');

$app->post('/events/rsvp/request', 'requestRSVP');
$app->post('/events/rsvp/invite', 'inviteRSVP');
$app->post('/events/rsvp/accept', 'acceptRSVP');
$app->post('/events/rsvp/attend', 'acceptRSVPInvite');
$app->post('/events/rsvp/cancel', 'cancelRSVP');
$app->post('/events/rsvp/hosted', 'getHostedRSVPs');
$app->post('/events/rsvp', 'getRSVPs');