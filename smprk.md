# Sampark

>Model
+ Has an array of events which will take place in that Sampark Venue
+ The array is feeded as soon as an event is created

>Controller
+ Regular Endpoints like create , destroy, Update, Get etc
+ Create Event also adds a folder to store .pdf and updates Sampark Array.
+ Myregis to view all my registrations in different Events
+ RegisUser to register the authenticated(ref as auth) user to register himself in an 
event  
+ Deregister to remove user from the registrations list of an event
+ Putattendance to help admin put 'present' to the participants
+ Eventregis to check regis of an event
+ addadmin and removeadmin to add user to the event's admin status.
+ the admin is required as auth.haspower ensures only a core or a admin of that event 
can put attendance