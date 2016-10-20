## CRC Cards

### Class name: User

|Responsibilities | Collaborators| 
|----------|-------------|
|Create User|Profile| 
|Update User|Preferences|
|Delete User|Message|
|See Messages from Other Users||
|Send Messages to Matching Users||

### Class name: Profile

|Responsibilities | Collaborators| 
|----------|-------------|
|Create Profile|User|
|Update Profile|Address|
|Delete Profile|Preferences|
|Knows User||

### Class name: Preferences

|Responsibilities | Collaborators| 
|----------|-------------|
|Create Preferences|User|
|Update Preferences|Profile|
|Delete Preferences||
|Knows User|

### Class name: Message

|Responsibilities | Collaborators| 
|----------|-------------|
|Create Message|User|
|Send Message|Profile|
|Delete Message||
|Reply to Message|




