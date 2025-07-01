Posting my notepad entry because it was getting out of hand. Incomplete.

Frontend
- [ ] Possibly move to seperate repo like SteamServerUI/Frontend and embed into main repo
- [x] Login and multi backend support fully functional
- [x] Advanced UI with nicer design
- [x] Themes
- - [x] 10+ handcrafted themes
- [x] Dashboard
- - [x] Console Card to read gameserver log
- - [x] Reload Backend Button
- - [x] Basic Start Stop for gameserver
- - [x] Show basic Kernel statistics
- - [x] Show basic CPU statistics
- - [x] Show basic RAM statistics
- - [x] Show basic Disk statistics
- - [ ] Activity Feed
- [x] Settings
- - [] Change password as user
- - [x] Change accesslevel as admin
- - [x] Change other users password and accesslevel as superadmin
- - [x] fetch available and change runfile related settings
- - [ ] Properly integrate detectionmanager with new Ui 
- - [x] Render old detectionmanager in iframe
- - Show vscode server tab with functional code server to edit all files on the server via protected socket
- [ ] Properly show if user accesslevel is not sufficient to access route
- [X] Log view
- - [x] Subscribe to all log streams and filter by timerange
- [x] Top Nav functional
- - [x] Show logged in user or unauthenticated if auth is not enabled
- - - [x] Show user accesslevel
- - - [x] Show user name

Desktop App
- [X] Functional
  - [x] Auto updater
- [ ] Needs more nav items in top bar now, only has Update section atm but not a dealbreaker
- [X] Functionality wise probably done, as it is essentially just serving the static frontend web files in an electron app with some router software that came in handy. -> Express
- - [x] Works on a nice to have / trust me bro (bro is express here) basis, didnt spent much time on electron for now

Docker container
- [ ] Code Server functional

Backend: 
- [X] The Backend is fully functional and works as intended™
- [X] On a more serious note, the backend is my finest work and is pretty much in a good state. While it needs some refinements and will probably get some more features and routes over time, it is very solid at this point.
- [X] Nice JWT auth middleware
    - [x] Works with JWT tokens
    - [x] Works with cookies
    - [x] Works with request headers
    - [x] Works with request params
- [ ] Manually go throgh each logger statement and refine it
- [ ] Remove all v5 routes and assets
- [ ] Add rate limiting to all routes, Ideally AuthMiddleware
- [ ] Add API endpoint list somewhere
    - [ ] This is an issue, because mux wont let me know which routes are registered with it currently
    - [ ] Swtiching to Gorilla Mux would be a solution but transitioning to another router is not ideal
- [ ] Refactor web package into more logical packages
- [ ] Install code server 
    - [x] Install code server on Linux
        -  [] Install without password prompt (sudo)
        -  [] Include into initial config maybe as it requires elevation for a breif moment
    - [ ] Install code server on Windows
        - [ ] At least permissons wont be an issue here lol

