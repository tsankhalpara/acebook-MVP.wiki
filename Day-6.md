## New client spec

DESCRIPTION
- Users love your app so much they want to feel like they have their own space to manage on your social media platform!

ACCEPTANCE CRITERIA
- User is redirected to their wall when they log in
/:user_id
- User can go to any /:user_id to see each user’s wall
- User can’t see any other user’s wall without logging in
- User is redirected to login page
- User can see other users’ wall when logged in
- User can post on any user’s wall and the post only appears on that user's wall
- User can not update or delete posts or comments apart from their own (on any wall)

FURTHER CHALLENGE:
- If the User doesn't exist, handle requests to /:user_id by redirecting to a custom 404 page saying that the user doesn’t exist
- The User’s username can also be used to form the URL
/:username

BONUS CHALLENGE:
- A User can choose between two or more different fonts AND background colours for their wall

## Plan
- Break down new spec into user stories/smaller steps:
- Create new page for personal wall
- redirect to personal wall after login
- prevent user from seeing any wall if not logged in
- redirect user to login page if URL invalid
- update post table to include 'wall_owner_id'
- acquire wall_owner_id from URL when creating new post
- filter posts according to 'wall_owner_id' and current URL

## What we achieved
- Create new page for personal wall
- redirect to personal wall after login
- update post table to include 'wall_owner_id'
- acquire wall_owner_id from URL when creating new post
- filter posts according to 'wall_owner_id' and current URL
- prevent user from seeing any wall if not logged in
- redirect user to login page if URL invalid
