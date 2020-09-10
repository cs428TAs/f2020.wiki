This would be a cross-platform React-Native mobile Android/iOS project. I love to golf, and when playing it is handy to use an app to track distance to the hole, your score, and other handy things. There are many apps that implement this, but in the few years of trying them out, the UI is either clunky or you have to pay to unlock features beyond the basics of entering your score for the round so far.

The main features I want from this app would be:
* Scorecard (entering score as you finish each hole)
* Distance from current location to the hole (I have web scraped some GPS data from local golf courses to use)
* Average shot distance for each club
  * user can track these distances by marking the location they hit from, then going to their ball and marking the end location, which we use to measure how far it was hit
  * this can provide average distances to suggest clubs to the user, as a caddy would


A bonus feature would be to implement small and unobtrusive ads in the app, because rather than charge users premiums to access features, I would rather pay my bills with golf-related ads that don't take much space/time in the UX.

This will require a backend server to store persistent data. I like using Django because it has some nice out of the box features.


## Interested Individuals

1. Brian Carter
2. Tyler Larsen
3. Ryan West