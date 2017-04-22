### v3.0.0 - Rewrite
* Sessions
* Session Manager
* Move confirmPassword, confirmedPassword, giveEmail, keepCape, joinMessage, messagetick, timeouttick, tries, wither, & startSession to Session class
* Email Manager
* JSON & YML Support
* SimpleAuth to PiggyAuth
* ServerAuth to PiggyAuth
* Tries for /forgetpassword
* Implement PlayerTimeoutEvent (currently unused)
* Auto Updater
* Individual player languages
* Bug fixes

### v2.0.1
* Checks if player trying to connect has same uuid as current player with same name
* Hides items til authenticated
* Password Filter
* Steve-Bypass
* Capes for registered players
* More configurable
* Fix blindness & invisibility being given even if disabled
* Progress Reports
* Choose what events to block
* Xbox bypass finally works!
* Keys! :key:
* Hold join messages & prevent quit messages for unathenticated users
* Join messages for new players
* Return to spawn when logged in
* Hide players til logged in
* Adventure mode til logged in
* Preregister
* Hide health, hunger, xp, effects
* Stop effects from ticking
* Boss Bar
* Fix timeout when logout, it kicks you once the last timeout task ends
* Fix errors caused by Slapper.
* Pin safe guard
* Now wait for email to finish auth session
* Fix error with adventure mode
* Now send attempt message only if attempts were made
* Different message for UUID & xbox live login
* Fix hunger at 0 after dying
* Block usernames as passwords
* Fix confirm password bug
* Fix register message not showing if not logged in by xbox live
* Fix adventure mode staying when logged in by xbox live or uuid
* Block accounts
* Events for developers
* Async
* Block too much players from certain IP
* Allow accounts to bypass login
* Unregister
* Mail Gun support
* Hash Cost
* Allow Head Movement
* Disable accounts from using pin

### v2.0.0
* Improved xbox bypass
* Config updater!
* Emails now send! 
* Emails get sent for /changepassword, /forgotpassword, /resetpassword, or an attempt to get into your account.
* Now reconnects to MySQL when disconnected.

### v1.0.9
* Fixed MySQL table not being created
* Email support! 
* SendPin Command 
* ChangeEmail Command

### v1.0.8
* MySQL support!

### v1.0.7
* Preparation for MySQL support!
* Fixed messages
* Xbox bypass, removed Xbox only (ClearSky only :unamused:)

### v1.0.6
* You can now use & for color codes

### v1.0.5
* Xbox only feature (ClearSky only :unamused:)
* Upgraded DB updater
* Improved /logout
* Improved messages

### v1.0.4
* Big Fix

### v1.0.3
* Added /logout
* Added tries
* Added DB Updater
* Track login attempts
* Bug Fixes

### v1.0.2
* Bug Fix
* Added confirm password for /register

### v1.0.1
* Added /forgotpassword
* Fixed inventory issues

### v1.0.0
* First Release