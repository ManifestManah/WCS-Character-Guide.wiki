# Chapter 1: Name and Restrictions
## Section 1: Race Name
* `[Race Name]`

This field is where you write the name you want your race to have.

This is also the name that will appear in the changerace menu.

A race's name must be unique, as you cannot have two races, that have the same name in your races.ini file.



## Section 2: Race Requirements
* `required = 0`
* `maximum = 0`
       
The field named 'required' represents the total level a player must have, in order to unlock and play as this race.

The 'maximum' field prevents any player with this total level or higher from playing as the race.

For example, if 'required' is set to 25 and 'maximum' is set to 100. Then players will be able to play this race, only if their total level is between level 25 and 100. If it isn't then this race is inaccessible to them.


## Section 3: Restrictions
* `restrictmap = ""`
* `restrictteam = 0`
* `restrictitem = ""`
* `teamlimit = 0`

Everything you want to restrict should be here.
On Restrictmap you'll put the maps that you want to restrict the race to be used on it, like:

Separated with an |.

On Restrictteam, you'll restrict the race to be used on a certain team, e.g.:

Terrorists won't be able to use it (adding = T or = CT also works.)

On Restrictitem, you'll restrict the player to use a certain item, while using this race.
OBS: I Won't give examples cause I don't know any names of item, never used shopmenu either.
