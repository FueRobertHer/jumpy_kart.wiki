# Frontend Routes + Components

- Root
  - App
<br>

#### These routes, defined in "App", will render components

- `/`
    - `main_page`
    - the splash page for new users
- `/lobby`
    - `lobby`
    - where users will create or join a game
- `/game`
    - `game`
    - `hud`
    - `instructions`
    - this is the location of the game itself, where the canvas is drawn
    - `hud` and `instructions` are displayed around the canvas to give context
- `/game/:roomId`
    - specifies which game room the user is in
- `/podium`
    - `podium`
    - `high_score`
    - these are shown at the end of a race to show results
- `/login`
    - `login_form`
    - existing users can login
- `/signup`
    - `signup_form`
    - new users can create an account

