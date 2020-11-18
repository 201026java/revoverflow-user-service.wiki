### RSS interaction
```
Rss data response:
{
    "userId": 13,
    "email": "user@rss.com",
    "password": "*****",
    "profilePic": null,
    "firstName": "User",
    "lastName": "User",
    "admin": false
}
```
```
Account entity:
    userId-int
    RSSAccountId -int
    points-int
    admin-boolean
    profile picture - (Stored as a blob, can be null)
    email-string
    firstName-string
    lastName-string
```
### Entity Relationship Diagram:
![ERD](https://user-images.githubusercontent.com/31218596/99594355-53b0a300-29b0-11eb-9e84-ba44a0c6d5a2.png)