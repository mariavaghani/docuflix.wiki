Docuflix is a clone of NetFlix. Docuflix gathers all the documentaries that you have and have not heard of. With Docuflix, a user is able to watch documentaries, add documentaries to their watch list, remove movies from watch list, sign up, log in, and log out.

# Timeline

## 1. Hosting on Heroku (0.5 days)

- Setting up production and development environments, figuring out branching

## 2. Schema Design / User Authentication (2 days)

- Setting up splash page from where users would be able to sign up, sign in, and sign out, as well as choose their watch profile
- Restricting logged out users to only see the splash screen
- Add an option for a demo user
- Docuflix should come with preloaded watch profiles for "guest" and "kids"
- Users should be able to manage their watch profile: create up to 3 additional profiles, edit the name, delete
- Display error messages on sign in
- Setting up some styling and positioning

## 3. Display documentaries (3 days)

- Finalize the source of seeded data
- Display movies on the page, separate them into categories
- Movies display as a small card on hover and start playing without sound. Pressing the unmute button would unmute them. The entire website should not make a sound until the user unmutes anything.
- A bigger movie card should display clicking on "Episodes & Info", clicking anywhere on the page would open the documentary in a watching mode
- Watch mode:
  - Would pause/unpause the documentary on click
  - Rewind and skip forward 10 seconds
  - Ability to adjust playback speed
  - Play fullscreen mode
  

## 4. Types of documentaries (1 day)

- Create separate pages for each documentary type, separate multi-episode documentaries into their own category
- Create a lightweight loading screen

## 5. Search (2 days)

- Users should be able to search documentaries by title, people and category

## 6. My List (1 day)

- A user should be able to add and remove documentaries from their My List from any screen if they encounter the documentary.
- Users should be able to open their My List from navbar

## 7. Production README (0.5 days)


***

## Bonus:

- Add likes and "Not for me" button
- "Not for me" button should remove the documentary from the list that is shown to the user
- watch mode to have ability to add subtitles
