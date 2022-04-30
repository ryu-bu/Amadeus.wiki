## Overview

We ultimately settled on using Google Firebase for the messaging functionality as it 
is well-documented, would be simple to implement, and is scalable. A rudimentary UI was 
then created in React Native that allowed for the creation of a chat room, as well as a 
Firebase account and project. This interface was then connected to a FireStore database so 
that the creation of a chat room in the UI would create a chat room document in this 
database. Each of the chat room documents is configured to contain information regarding 
the most recent message (which is updated when messages are sent in the app) as well as a 
collection of documents that each represents an individual message in that chat room. 

A reading functionality for the UI was then implemented so that after creating a chat 
room, the app retrieves a list of chat rooms from the documents in the main collection in 
the FireStore database. To implement messaging, we utilized the react-native-gifted-chat 
module to provide a user-friendly interface for sending and reading messages after joining 
a chat room through the associated discover tab. This tab was then connected to the 
FireStore database by storing individual messages as documents within the chat room 
collections. These message documents contain the actual text sent in the message as well 
as other metadata, including the ID of the user, the username of the user, and the creation 
time of the message. Messages are cached on the user’s device once received using SQLite 
to reduce latency between the opening of a chat room and the displaying of messages. 
Caching the messages locally also allows for the future iterations of the app to allow for 
the user to brose messages while offline (a feature not available in the current version of 
the application). A full overview of this system is depicted in the figures below.

Chat rooms are able to be created with any user in the "discover" list in the messaging tab. This
list is currently populated with all the users who currently exist in the users table.  

## Module Overview

![Untitled Diagram drawio](https://user-images.githubusercontent.com/26584635/166087520-27253ac6-29df-4640-b4b7-2054437f8e2f.png)

## System Logic Flow

![image](https://user-images.githubusercontent.com/55998466/166082919-76004e93-bb07-4f8d-b9e0-c666dbf9192d.png)

## Utilized Packages

firebase 9.6.10  
react-native-gifted-chat 0.9.11   
expo-sqlite 10.1.1   
axios 0.24.0  