Notification system utilizes kafka streams. Users first subscribe to a musician. The subscription_handler stores this information in the db and the embedded kafka producer sends this record to the kafka server simultaneously. 

Ex.
```
c4561cc6 - 7 b33 - 48 f9 - b121 - 1 b9aa51f2772 {
    "followers": ["ExponentPushToken[WSv6IPPCGJ5Aq8Fo85URJp]"]
}
```
The key (first half) is the musician’s id, and the value is the push token of the user’s device, so it can be used to receive push notifications. 

When the subscribed musician uploads a new gig, the gig_handler updates the db and also the embedded kafka producer sends its record at the same time. 

Ex.
```
c4561cc6 - 7 b33 - 48 f9 - b121 - 1 b9aa51f2772 {
    "gig_id": null,
    "host_id": "c4561cc6-7b33-48f9-b121-1b9aa51f2772",
    "gig_name": "Test",
    "host_name": "Ryuichi Ohhata",
    "description": "",
    "genre": "On",
    "location": {
        "name": "Downeast Cider House, Marginal Street, East Boston, MA, USA",
        "lat": 42.36427939999999,
        "lng": -71.0324945
    }
}
```
The key here, again, is the musician’s id, and the value is the gig information the musician just uploaded. 

Kafka enricher listens to any new incoming records from musicians. When receiving a new record, it looks for the corresponding record in the subscription topic in the server and matches them, making the users’ push tokens as its value and gig information as its value. 

Ex.
```
c4561cc6 - 7 b33 - 48 f9 - b121 - 1 b9aa51f2772 {
    "gig_id": null,
    "host_id": "c4561cc6-7b33-48f9-b121-1b9aa51f2772",
    "gig_name": "Test",
    "host_name": "Ryuichi Ohhata",
    "description": "",
    "genre": "On",
    "location": {
        "name": "Downeast Cider House, Marginal Street, East Boston, MA, USA",
        "lat": 42.36427939999999,
        "lng": -71.0324945
    }
}
```
Enricher data consumer is an independent program that has a kafka consumer subscribed to the enriched-data topic. When receiving an enriched topic, it sends the gig notification to all the push token owners in the follower field in the key. 


![kafka](https://user-images.githubusercontent.com/55998466/166081452-fc2a9fa2-cfab-4d58-b03e-c3a44fc7c758.jpg)

