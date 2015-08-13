Welcome to the rnd-break-choice wiki!

==============================
First prototype: Proto-v.1.0.0

No GUI, run in shell only. 
Use a dictionary to store possible break options, and a brief description 
of the break from the article:
@ https://open.bufferapp.com/science-taking-breaks-at-work/?utm_content=buffer4aa0e&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Pseudo:
-----------------------------
`WHILE true`
    `GET a random break option`
    `DISPLAY its value`
    `ask to reroll`
    `IF reroll = yes`
        `GET another random break`

=======================
Ideas for Proto-v.1.2.0

Use a txt file to read breaks and descriptions from.
populate a list/diciontary with the contents of the text file.
   look into using JSON with Python or maybe XML. 
---------------------
###Other thoughts
Pomodoro timer.

push notifications will include a break idea that suits the current break length
web app? Apparently it's possible in HTML5 to create push notifications on devices, but I'll have to look into that more.

If I implement a timer it needs to be 100% customizable, and it should automatically change from one task to the other. Most pomodoro timers fall out of sync with your actual schedule because you don't usual hit the stop/start button at the precise intervals. It makes the app feel clunky because you're constantly resetting it. Personally I often end up just using my watch.

ie. When 25min is up, it shouldn't be an alarm that needs to be turned off - that's stupid. A simple notification on my PC and phone telling me to take a 5min break is enough. I shouldn't have to "answer" to the alarm and press "start" to time my break, it should happen automatically. 

I also think a pomodoro timer needs to be able to loop. 
Let's say I want to schedule a pomodoro session of 4 work/break blocks, followed by a 30min break. The app should continue to run after the whole cycle is complete until I either shot it off, or some preset condition that I define as a user is reached. Maybe I want my work sessions to happen at the same time everyday. It would be nice if I could set the app once, and it just ran like a calander app. Reminding me "hey slacker, it's time to work - you have 25min 'till your next break. Go!". 

My challenge is going to be deciding what technologies should be used to create this app. I'm wondering if all of this can be possible in a SPA made on the MEAN stack? If so, it's the way I'd like to go. If not, I need to think about portability, but for starters I really just want this to work on my Windows 8 phone/PC as one of Microsofts new uni apps.