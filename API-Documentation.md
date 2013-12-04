## Key resources

The following is a list of the key models in the Memverse application that you are likely to consume:

User           - account information for individual user

Verse          - a single verse in a specific translation

Memverse       - a single memory verse belonging to a user, contains memorization interval, difficulty etc.

Passage        - a contiguous collection of memverses (will not cross chapter boundaries)

ProgressReport - a daily entry in the user's progress log 

## Authorization Code Flow

https://github.com/applicake/doorkeeper/wiki/Authorization-Code-Flow

## Development

There is a rudimentary client which can be used to explore the API.

https://github.com/avitus/doorkeeper-devise-client

Start it on localhost:3001 (or any port other than the one the Memverse server is running on.) It will allow you to Oauth using Memverse and then explore the API.

