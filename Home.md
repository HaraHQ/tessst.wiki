Welcome to the tessst wiki!

This project required for interview test on SSS; from all tasks, I try to convert all sub tasks into:
- create only two pages:
  - home => which i translate into Home page with route => /
  - users => which i translate into Users page with route => /users
- have navigation component with:
  - navigation for route => since we have multiple pages
  - a button that load from users.json => i think this is to simulate login
- persistent data when user changing:
  - actor who click the login button (see above) => will get a user data that stored on browser
  - when changing page => stored data will persist and not removed until the actor click name (which previously login button) to remove the data
  - when refreshing browser, quit, re-open browser => data still exist
- user card component that will be highlighted using the active user (which logged on user):
  - i try to made differs => when user is logged on then the user cards will show on Users page, when user not logged on then it show only a text 'Users'
  - logged users highlight => user that highlighted will get status Online (flashy green), and the other will set status Offline (greyed out)
- simulated api call:
  - since I use user tokens json file on backend (api page of nextjs) => i make the api call is called by using user id, then it will take the token from user tokens json, and it will return to front end
  - pause the time for simulate api call => after getting the response from api call, i make a timeout process for 4 secs (to make the process so much look a like a real api call)
  - after simulating api call => set the token below user status (ie: Online/Offline), the token is taken from online generated token wallet (i forgot the site name and url), while waiting the api response on timeout, it only show 'Loading' text
- using nextjs and tailwind:
  - nextjs => yes
  - tailwind => yes
- upload to github and deploy to vercel:
  - github => yes, this is the repository and this is wiki page of its repo
  - vercel => https://tessst-pi.vercel.app