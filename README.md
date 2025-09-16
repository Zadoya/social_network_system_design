# Sotial Network - System Design
---
The homework for course by System Design. This is spetial social network for travelers, which will allow to make in future:
- publicate travel posts with photos, short description and a link to a specific travel destination
- rate and comment on other travelers' posts
- follow other travelers
- search for popular travel destinations and view posts from these destinations
- view other travelers' feeds and the user's feed based on subscriptions in reverse chronological order

## Functional requirements:
- creation / editing posts (with photo, 400 sign description and geoposition)
- rating and and comment(400 sign) on other posts
- follow other travelers
- get list of followers / following
- search for posts
- view feeds
## Non-functional requirements:
- 10 000 000 DAU
- availability 99,9%
- user posts 3-7 per week, view 50-65 posts per day, make 5-6 rates and 1-2 comments
- user spends 30 min per day in app
- data are always store
- each user can have 10 000 000 follower and follow 1 000 users
- time for posting new post - 3 sec
- time for rate and comment - 1 sec
- geo distribution is not needed (service will work in CIS countries)
- has seasonality (July, August, January)

# Basic calculations
---
