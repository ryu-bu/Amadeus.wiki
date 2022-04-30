## Overview

Our backend consists of three main components – a login handler, a database handler, 
and Kafka. Both the login handler and the database handler are written in Python, but the 
Kafka component is written in Java due to the language’s extensive support for the Kafka 
technology. For more details on Kafka and how it used in the project, visit [The Subscription Subsystem Wiki Page](https://github.com/ryu-bu/Amadeus/wiki/Subscription-Subsystem). Together, they provide APIs to make the frontend fully functional.

The login handler currently supports Google login. When a user logs in with their 
Google account, it sends the user information to the handler. The handler verifies the user 
by comparing the “aud” value against the Google Client ID in our backend configuration 
to authenticate. 

The database handler serves as an intermediary between the frontend and the 
PostgreSQL database. The GET, POST, and DELETE API calls will retrieve, update, and 
delete rows from the database, specifically in Users, GigPlayers, and Gigs tables. The 
database handler endpoints are as follow:

* /users
    * GET returns all the users
    * PUT updates the user table
* /user/<id>
    * GET returns one user specified by the id
* /gigs
    * GET returns all the gigs
    * PUT updates both the gig and gigPlayer
    * DELETE delete both the gigPlayer

## Database Table Structure

![Untitled Diagram](https://user-images.githubusercontent.com/55998466/166082269-07d38306-1d37-4b9e-923d-a209bb9aaad0.jpg)

## JWT Flow

![jwtflow](https://user-images.githubusercontent.com/55998466/166082638-ae8f15a2-ee63-458d-81a9-bf5b970dd579.jpg)

