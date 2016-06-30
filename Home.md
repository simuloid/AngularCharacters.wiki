# Welcome to the AngularCharacters wiki!

# Introduction
It started with a desire to have my D&D 3.x character sheets displayable on my Palm Pilot.  But then I wanted them to be somewhat interactive, like being able to tap on a skill and have it roll and tell me what DC it made.  But then my GM switched to [FantasyCraft](http://www.crafty-games.com/).

I originally wrote straight HTML, then I added JavaScript to support the interactivity.  Then I thought it would be nice to have some of the entries computed, meaning that instead of just text, the ability scores and so forth would have to be represented as actual data.  That's when I started using Angular, so that I could just include expressions in my HTML.

Using Angular was kind of a pain in the ass, but it allowed me to implement much more elaborate expressions, such as
to support conditions (stunned, slowed, bleeding, etc) that modify ability scores, and have the modified ability scores impact the computed skills values.

