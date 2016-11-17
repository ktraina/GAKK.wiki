# Class diagram : User

|User
|-------|
|Email : string <br> Password : string <br> Profile : Profile <br> Preference : Preference <br> Messages : Messages <br> Username: string |
|Log in <br>  Log out <br> Validate email address <br> Validate password <br> Delete user <br> Send message <br> Receive message |

# Class diagram : Preference

| PREFERENCE |
| ---------- |
| Smoker : boolean <br> Cleanliness level : integer <br> Gender : string <br> Pet friendly : boolean <br> Outgoingness level : integer <br> Quietness level : integer <br> Looking for residence: boolean<br> Street: string <br> City: string <br>  State: string <br> Postal_code: string <br> Longitude: float <br> Latitude: float |
| Validate all fields |

# Class diagram : Profile

|PROFILE
|-------|
| User name : Users.username <br> Is a smoker : boolean <br> Cleanliness level : integer <br> Gender : string <br> Pet Friendly : boolean <br> Outgoingness level : integer <br> Quietness level : integer <br> Has residence already: boolean <br> Street: string <br> City: string <br>  State: string <br> Postal code: string <br> Longitude: float <br> Latitude: float |
|Validate all fields

# Class diagram: Messages
|MESSAGES
|-------|
|Sender : Users.username <br> receiver : Users.username <br> Message content : string <br> Read : boolean | 
| Validate all fields <br> Notify user |

# Class diagram: Matching
|MATCHING
|-------|
|Matcher : Users.username <br> Matchee : Users.username <br> Matching metric : float <br> Matching weights : float <br>  |
| Generate matches |
