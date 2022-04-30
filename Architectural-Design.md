Amadeus relies on a basic decoupled architecture -  an architectural approach that allows each computing component to exist and perform tasks independently of one another, while also allowing the components to remain completely unaware and autonomous until instructed.

## Framework decisions

We chose React Native and Expo as our frontend framework and Python Flask as our
backend framework. React Native was chosen for its low barrier to entry, as well as its
extensive library of application plugins compatible with IOS environments. As for the
backend, one of the team members had experience with building back-end servers using
Python Flask and RESTful, which would be responsible for creating the endpoints.


Also in the backend, Kafka was chosen to be responsible for the real-time processing
and notification system. After deliberating upon the best way to implement a chat
room functionality, and we found Google Firebase to be the best API to develop the
chat room for our purposes. PostgreSQL was chosen to be our main database, as we required a relational database to handle the user’s relations with their data including
genre, live shows attended, or instrument they play. PSQL additionally supports non-relational data which increases the freedom with which we can iterate upon the existing
application.

## Architecture Overview
The significance of the decoupled architecture to the application becomes apparent
when looking at the figure below. The user creation screen will be the main entry point for a
new user (i.e. a user that isn’t already in the database). A tether to the user handler
and login handler in the API ensure that this process runs smoothly in the backend and
reports the results back to the frontend. Once the user has been successfully verified
and created, they are sent into the main contents of the application. Here, the user
will be able to access the various features of the application, including a map, their own
profile, a profile search page, and a messages page. 


![PDR_sys_arch](https://user-images.githubusercontent.com/55998466/166081757-0d1940a4-9c52-47a6-a55c-d0f6209a5eee.jpg | width=100)

