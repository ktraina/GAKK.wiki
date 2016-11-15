# Class diagram : User

|User
|-------|
|Email : String <br> Password : String <br> Profile : Profile <br> Preference : Preference <br> Message : Message <br> Username: String |
|Log in <br>  Log out <br> Validate email address <br> Validate Password <br> Delete User <br> |

# Class diagram : Preference

| PREFERENCE |
| ---------- |
| smoker : Boolean <br> cleanliness_level : integer <br> gender : String <br> pet_friendly : Boolean <br> outgoingness_level : Integer <br> quietness_level : Integer <br> looking_for_residence: Boolean<br> Street: String <br> City: String <br>  State: String <br> Postal_code: Integer|
| Validate all fields |

# Class diagram : Profile

|PROFILE
|-------|
| user_name : users.user_name <br> is_a_smoker : Boolean <br> cleanliness_level : Integer <br> gender : String <br> pet_friendly : Boolean <br> outgoingness_level : Integer <br> quietness_level : Integer <br> Has_residence_already: Boolean <br> Street: String <br> City: String <br>  State: String <br> Postal_code: Integer <br> Longitude: float <br> Latitude: float |
|Validate all fields

# Class diagram: Messages
|MESSAGES
|-------|
|sender : users.user_name <br> receiver : users.user_name <br> subject : string <br> message_content : string <br> read : Boolean | Validate all fields <br> Send message <br> Receive message <br> Notify user 

# Class diagram: Matching
|MATCHING
|-------|
|matcher : users.user_name <br> matchee : users.user_name <br> matching_metric : float <br> matching weights : float <br>  | Generate matches 
