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
IMAGE OF ERD HERE