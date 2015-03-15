I wrote this game in a week, between March 7th and March 14th, 2015.

Going into the project, I feared the short timeline, but, having taken time off work, and devoting myself to writing the game 100%, I actually found the 7 days to (sort of) be plenty of time.

I've never actually finished a game, before. I would normally slave away in my spare time for a couple of months, get something pretty cool together, and then come up with some other idea that I've got to work on, right now. I've got several shelved projects, all of which would make a pretty cool game, if I could just decide on a set of features, write them, and call it done. Of course, without a looming deadline, it's really easy to either get new ideas for features, and keep adding to the game, or, as mentioned, get another idea, and just switch gears to doing something totally different.

The 7 days makes for a really good line in the sand. I spent about 3 weeks, leading up to the challenge, deciding what the game would be - choosing the core mechanics that would make the game stand out; breaking it down into milestones, day by day; pondering my class structure/code design - and when it came time to actually execute on the plan, I felt calm, relaxed, and fully prepared (this of course, wasn't the case, really... but I _felt_ pretty good going in.

The first 4 days went especially well. I was ahead of my milestones by an hour here, three hours there. I felt really good about the progress. Beyond day 4, there was a bit of trouble. I found a bug in my RoguePy framework, and had to spend a few hours ironing that out. I ended up three hours behind for the end of day 5 milestone. Still I soldiered on.

My original plan only really extended to the day 5 mark, as I knew there would be features I had failed to think about (like, you know, a Victory condition) that I'd need to take care of near the end of the project, and I planned on day 7 being specifically devoted to balance/packaging things up nicely, as a single executable file on as many platforms as I could.

Well, the best laid plans oft go awry.

On day 6 I ended up adding three features I hadn't considered, which, once conceived, I couldn't leave out. Audio, Fading "internal dialog" messages that the player triggers by decending into the mine, and the aforementioned victory condition. All this, along with the planned play-testing, and balancing (which, admittedly, got neglected a bit.. I still have no idea if the game is winnable, though I suspect it is, if you're really careful :/).

Day 7, I completely spent fighting with a couple last minute bugs that I somehow hadn't encountered, and then, with about an hour left, set to the task of getting stand-alone executables together for Linux and Windows.

Without a Windows machine to test on, that was a real pain, and I was unable to get it done in time, on either platform.

As it's not writing code, I will probably continue in my attempts, and will update the releases periodically when I've got something that I think is worth adding.

No new features/balancing will be done from this point forward, though, if I receive feedback about any playability issues (maybe things like making fullscreen optional, without editing the code) I may consider adding these features.

You can find some feature addition lists for each day on the following pages:

[[Day 1]]  
[[Day 2]]  
[[Day 3]]  
[[Day 4]]  
[[Day 5]]  
[[Day 6]]  

**Shortcomings**  
For the most part, I achieved everything I set out to do for the challenge. There are, however at least a couple known bugs that I just didn't get a chance to address. As far as I know, nothing game-breaking though. They include (but are almost certainly not limited to):

- Sometimes AI path-finding gets out of sorts, and enemies just stay put. I haven't see this in some time, so, it's possible it's no longer an issue, but I have not gone back and specifically addressed it.
- Arrows sometimes get a bit wonky - they'll immediately veer off and land on the floor sort of beside the player. When it's happening, it will happen over and over, but seems to be fixed by moving around a bit.
- Sounds play out of turn, sometimes - as I only jacked the sound stuff in on day seven, and as an afterthought, I spent exactly zero time trying to figure out why this happens. Usually in the depths of the mines, a bunch of the different sound effects will play, haphazardly, and without any rhyme or reason. I've heard the death sound, which is only triggered in one very distinct spot in the code, so, I've got no idea what's going on here
- Ai sometimes gets to take endless turns. Seems to only happen in rare cases, when you're clipped in to the anchors and ropes. The enemy ai seems to get a chance to update itself on every frame, rather than when the player actually takes a turn, as it should be. Seems to sort itself out after a couple seconds. Must be setting the turnTaken flag incorrectly, somewhere :/

As far as I know, that's it, but, please, let me know if you find any more. You may submit an issue in this repository. (Though I won't actually be addressing any issues, I'd be very happy to learn about any bugs that are in there, if for no other reason than to not make the same mistakes again in future projects).