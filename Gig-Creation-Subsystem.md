The gig creation system exists at the intersection of the database and the Google 
Maps API. Using the location autofill features provided by the Google API, we can help 
the user pinpoint exact locations that will get uploaded to our database. The exact fields 
that the application requests for a gig can be seen in Figure 3.2 (c). These fields are stored 
in our database and are tethered to the existing user. 

Upon switching to the map screen, the existing gigs from both the active user and 
every other user in the application will be pinned on the map, along with the gig’s name, 
description, and genre. The exact latitude and longitude can be pulled from the Google 
databases.