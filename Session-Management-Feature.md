Changes in the Session Management Branch of the wiki.

* The /api/login path returns one more parameter upon successfull login: 'token'. 'token' is the key for a session token, which can be used for the rest of the session.
* A session is automatically terminated and the user logged out if there are no actions for 10 minutes.
* TBD