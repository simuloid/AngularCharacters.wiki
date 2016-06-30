# Welcome to the AngularCharacters wiki!

# Introduction
It started with a desire to have my D&D 3.x character sheets displayable on my Palm Pilot.  But then I wanted them to be somewhat interactive, like being able to tap on a skill and have it roll and tell me what DC it made.  But then my GM switched to [FantasyCraft](http://www.crafty-games.com/).

I originally wrote straight HTML and made the character sheet look like an actual character sheet.  But then I discovered that what works well with paper didn't work well on my browser platform.  There's a lot of wasted space on a printed character sheet, logos and names.  The whole header with the character's name, size, current level, class, etc. is almost never needed during the game.  You can remember your name and class, I hope!

## Redesign

So I redesigned the character sheet so that all parts of the sheet were visible at once, even on a tiny screen.  I represented the parts of the sheet as big buttons, and tapping on one would expand to that section.  To do this, I needed to add JavaScript to what I was doing.

Then I thought it would be nice to have some of the entries computed, meaning that instead of just text, the ability scores and so forth would have to be represented as actual data.  That's when I started using Angular, so that I could just include expressions in my HTML.

Using Angular was kind of a pain in the ass, but it allowed me to implement much more elaborate expressions, such as
to support conditions (stunned, slowed, bleeding, etc) that modify ability scores, and have the modified ability scores impact the computed skills values.

