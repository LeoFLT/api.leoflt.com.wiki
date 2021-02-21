# api.leoflt.com
## Current API version: 1.0.0

### Endpoint
#### https://api.leoflt.com

### Overview

This API's main purpose is to mock the official [osu!api](https://github.com/ppy/osu-api/wiki/Home), for exclusive use in the [osu! Tournament Spreadsheeting Contest](link_contest). It has the exact same behavior as the osu!api (by design), to simulate how a spreadsheeter would interact with it as closely as possible.

### Terms of Use

To be used strictly in the [osu! Tournament Spreadsheeting Contest](link_contest).

There are no rate limits of any nature in place. However, you will be graded on your ability to balance/throttle your requests in relation to the other competitors. All requests _will_ be logged, strictly for grading purposes.

#### The information that is stored in our servers is:
- the API key that generated the request and relevant info attached to it (the requesting user's osu! username and user ID)
- a timestamp generated at the moment the server receives the request
- the user ID that was queried (valid or not)
- the cumulative amount of queries performed to date

**All information stored will be destroyed after the contest is over**.

### Requesting Access
Your API key is generated at the time of signup. You may consult your current key at this [link](link_api).

## User

### /get_user

##### Overview
Retrive information about a user.

###### URL
    /api/get_user
##### Parameters
- `k` - API key **(required)**.
- `u` - The user id to query **(required)**.

##### Response
A JSON string containing user information.
```json
[{
        "user_id" : "500",
        "username" : "Packston",
        "country" : "CO",
        "pp_raw" : "16448",
        "pp_rank" : "10"
}]
```

### User profile image

##### URL
    https://api.leoflt.com/avatar?user_id

