# Notes from Code Inspection
### Review for Code Written by Guy and Keir
Moderator/Recorder: Keir
Reader: Guy

Feature we reviewed: Matching (match.rb, matches_controller.rb,matches/index.html.erb)

We first reviewed previous updates made during a peer review between Guy and Kourtney.  When they went through the code, they noticed that the match algorithm was written in a way that would sometimes result in User A showing up as a match for User B when User B did NOT show up as a match for User A. They only wanted matches to show up in the match list if the two people were both matches for each other, so this was a problem they fixed.

The second thing they noticed wasn’t really a bug, but we decided the way the algorithm calculated scores should be modified, because the way it was currently working would result in practically no matches. If the users’ genders, smoking, or pet preferences did not match, they would automatically not be a match. They wanted to change it so those preferences would factor into the final score, but not total disqualify a match. 

Both these issues were fixed. 

We then reviewed the updated code.  In general, we determined it was much improved from the earlier code.

The updated code restricts a match to the case when two users both match on with > 50%.  Our current test data can cause a limited number of matches.  This design decision was discussed and whether it should be less restrictive.  It was flagged as an issue and decided we need more profiles to determine whether the threshold should be at that level.  There was agreement that a limit needs to be in place and that it should be two way.

Additional users will be created to resolve the issue.

### Review for Code Written by Kourtney and Akila
Moderator/Recorder: Kourtney
Reader: Akila

Feature we reviewed: Adding pictures to user profile (picture.rb, pictures_controller.rb)

The main problem we found here was that there are no validations on the pictures that can be uploaded to a user’s profile. A user can upload a picture of any size or file type. This can be a security risk. Also, allowing any file type to be added could potentially cause the system to crash if we are not expecting it.

This issue has not yet been fixed. 
