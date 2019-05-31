## Plan
- Travis update (test update)
- wall welcome message (e.g Users Wall)
- Url username (be able to go to /username to reach a users wall)
- If the user doesn't exist go to custom 404 page
- Users index page (have a list of all users which links to their walls)
- responsive design 

BONUS:
- choose from 2 fonts
- choose a background colour

## What we achieved

- Now able to use username as URL suffix. Our program uses the URL ID (entered as a user name) as a parameter to search the users table for a matching name and returns the ID, which in turn can be matched against the 'wall_owner_id' in the posts table to render all relevant posts.
- Welcome message is now specific to current user.
- Custom error messages implemented
- User index page made under '/users/all', to allow for easier navigation.
- Added new user stories to readme.md.


