# Devlog Week 12 (Mario):
### Questions:

1. Devs for the game got a lot of inspiration from a lot of places / people - what was the most surprising inspiration to you?

The Disney one was interesting. Mario is the Mickey Mouse of video games, so seeking inspiration from Disney makes sense.

2. There were a lot of wild market forces working for and against the game (competing consoles / chip supply shortages, etc...).  You think the winds of the market are any easier today?  Or more difficult? 

The winds of the market I think are definitely more difficult. On the one hand, games back then were extremely hard to program (assembly makes my eyes bleed), but that meant that there was less competition. These days, the market for game consumers is definitely bigger, but now game development is so accessible to everyone that the competition is astronomically higher. Especially on platforms like Steam, it's very difficult to be seen. It's not easy to be an indie dev :/. On the bright side, game dev work is easier now that we don't need to write code in assembly.

3. (BONUS) What do you think of Nintendo's marketing during this era?  How's it different from marketing games of today?

The Wizard... just... wow... I love the blatant product placement "Oh my gosh! he has a Power Glove™!" Movies these days are definitely a great way of selling merchandise, but they usually don't just outright say the name of the product.


# Devlog Week 11 (Death Loops):
### Questions:

1. Upon reflection, have you found yourself falling into any of the death-loops that Derek mentions, even on a small scale, in any of the projects you've been involved with at Game Center?

Yes, definitely. I always have the bad habit of trying to reinvent the wheel. Unity is such a powerful tool because it supports so many different tools that let you do things quickly (ie, building levels, making UI, pathfinding, movement etc.). It is hard to judge which tools it is worth it to pick up, learn, and figure out how to apply to my projects than it is to just make something new on my own, that I already know how to use. An example of this is animations. For simple movement, scaling, or rotation animations I would always make a coroutine that Lerped or Slerped or SmoothStepped my objects. I would try to make the code replicatable so I could use it for many different objects but after a while this turns out to be a lot of code. In INK, all of my menus, scene transitions, and fixed camera movements used Lerps to fade in and out, when in reality it would have made a lot more sense to use Animations from the beginning. I ran into problems with conflicting coroutines, so in an effort to simplify things, I ended up converting everything to animations the week before the project was due, and the animations were faster and smoother, but it still took time. I should have used the unfamiliar tool to begin with, and I lost time because I didn't. On the other hand, recently with Shader Graph I've been running into difficulties. Shader Graph is quickly catching up to the shader tool I'm most comfortable with (Amplify), so it makes the most sense to learn it and use it (also I was required to). But I spent such a long time trying to figure out how to make it do what I wanted that I lost a lot of time.

The stuff in the reading about saving polish until the end of a project is really good point. I always over-polish while I'm working and it leads me to spend too much time on certain things without knowing when is a good time to stop and move on.

2. Assuming the financials were relatively stable, would you rather commit to working on a long-term project (Cuphead, The Witness)? Or working on smaller, tighter release schedules, a la, the early Marios? No wrong answers, just riff!

I find that with long-term projects it is easy to get lost in the massive amount of interconnected code that piles up over time. I've never been able to work on a project that was longer than 1 month, so I really don't know if I prefer long-term stuff, but I think it would be super interesting to spend a long time taking the time to plan out a really deep project. If I am spending that much time on a project, I would want to make sure I would be happy working on it for that time, so spending a long time designing would be interesting.

# Devlog Week 10 (Darklands):
### Questions:

1. Considering the state of affairs, how are you feeling about your project right now, a week into it?

Things have been going pretty well. I've had a lot of time to do research and develop my systems which is really nice. I've focused solely on the portals and making them work and look good, and I've gotten to the point with my focus that I know more or less what I need to do to make them function as they did in the original portal. The problem is I'm not entirely certain the specifics of 'how', and I need to determine which are worth implementing. Picking and choosing is going to be in the game is going to be interesting. 

2. What are you working on this week? Is there anything you are working on that you don't know how to do yet?

I've been working on the functionality and visuals of the portals in code, and I think I can put in one more solid week before I should probably say "okay, they're as done as they're going to be" and work on other stuff. As for what I don't know how to do: Recursive portals. I want you to be able to see into other portals from the PoV of a portal. I've seen some other people do it but I'm not sure if I can. The necessary knowledge of shaders might just be too much for me.

3. Where did Darklands fall apart at the development level?

"All told, it was one heck of a proposition for a company that had never made a CRPG before. Had Stealey been interested enough in CRPGs to realize just how unique the idea was, he might have realized as well how doubtful its commercial prospects were in a market that seemed to have little appetite for any CRPG that didn’t hew more or less slavishly to the Dungeons & Dragons archetype. But Stealey didn’t realize, and so Darklands got the green light in mid-1990. What followed was a tortuous odyssey; it became the most protracted and expensive development project MicroProse had ever funded."

While I think independence, risk-taking, and creativity are essential to making any good game, when you are the head of a studio and people rely upon you to keep the business going so they don't starve, you need to be sure that you aren't wasting so much of their time and money on a project that you haven't put in the time to research if it is viable.

This project sounds an awful lot like Kingdom Come: Deliverance (which I am currently playing). With that game, however, the developers were able to use Kickstarter to crowdfund $1.1 million prior to development, which is not something Microprose could have done at the time.

4. If you were in charge of Darklands' development team, what would you cut from its design? What would you keep? And why?

From its design *process*, I would have cut the part about the entire process being improvised - what were they thinking? No design document ?!?!?! D:

Another cut: if your text-based town traversal is taking cues from Colossal Cave Adventure (a game where getting lost is the point) you're making a mistake. Provide directions, make it optional for side-activities, provide an easy way out, or wait until 3d graphics get good enough for you to do it mount-and-blade style.

I also don't like generative narratives... It's funny that I'm enjoying Kingdom Come so much right now when its great great grandfather sounds like a nightmare.

I appreciate uniqueness and attempting new idea. Without games like Darklands, the world of games would be horribly bland. Sometimes games need to be sacrificed on the alter of innovation due to their own flaws so that their innovations can live on.

# Devlog Week 9 (Community):
### Questions:

1. Do any public gaming opportunities / conventions exist in the community where you're from? If so, what are they? If not, how have you managed to find your own gaming communities, either within our outside of school?

Yes - Pax East is held in Boston every year, although to be honest I've never gone. There are several indie game developer groups - some general indie game development groups (Boston Indies), some for Unity users (Boston Unity Group), Unreal users (Boston Unreal Engine Meetup), VR devs (Boston VR) etc, and I've been to some of those. Those are game *development* groups, not playing groups - which I don't tend to be super involved in - but they're great communities. Very helpful and supportive.

2. If you were in charge of running a gaming 'club' or community gamedev scene, what would that look like? Would game jams be involved, like with Marvila's Library program? Lay out a dream scenario.

I think inclusivity and accessibility would need to be the first priority to make sure it's open to everyone of all ages, genders, backgrounds etc. Although this isn't unique to gamers, there is a large portion of the gaming community that has very little exposure to face-to-face interaction with diversity. They can form a lot of their world-view from their experiences in and around games, so it is important that people are constantly learning and feeling safe.

3. How are you feeling about the way this Final work is coming together? We're in a decidedly extraordinary situation, so feel free to riff here. 

I think it's going fine. I spent my time trying to get the primary function and visuals of the portals to work because that was going to be the most difficult thing to program, so now we can focus on the rest of the game for the rest of the development period. I have plenty of time to work on my coding and I love doing it so I'm not too worried. I need to stop myself from cringing sometimes when I see my teammate's unfinished, uncommented code but this is the first week and there's plenty of time to work on that stuff.


# Devlog Week 8 (Dead Space):
### Questions:

1. How did you feel about the way Glen Schoenfeld handled the various development challenges / opportunities of Dead Space? Especially that scene?

I respect his determination to get the scene done, and it's great that he developed this system of going through the layers of a problem, but at a certain point it's very important to know when to stop and save your effort for another project. He said himself that he needed to cut 2 features because of this one 40 second sequence and it's very important to choose your battles.

2. Do you see yourself wanting to take on these sorts of development challenges at some point in your professional future? If not, what sort of dev challenges would be most interesting to you? If you don't know, that's fine - just riff on the topic however you want.

When I took CS courses at Johns Hopkins (where I transferred from) many of the courses focused on unit testing. Unit testing is essentially the practice of writing a second supplementary program to your primary program to test it. This is great because you have thorough tests and you know your code works, but I found that I always hated making them. We were graded on them so I always needed to spend a huge amount of time making sure they worked. The problem is that I spent twice as much time trying to get my testing software to work than I did with the code it was testing. I found that instead of testing for each place the code could go wrong, it made much more sense to just test small code blocks to make sure they worked and then move to the next one. I was using the "layers" approach without knowing it, and the school was teaching me to use the method that the Dead Space developers were running into trouble with. 

3. Group work is next. What are you looking forward to in terms of working with a group for this next project?

I'm looking forward to having other people who can handle areas like writing/art/sound/music/implementation while I focus on what I'm good at. While it's cool to be a jack of all trades, it's nice to just focus on my specialty. I would also love it if I wasn't the only person taking on the coding.

4. Anything about group work that generally gives you concern?

People keeping up with git repositories, me putting in more effort than others.

# Devlog Week 5 (Polycount):
### Questions:

* What is your favorite game audio experience of recent memory?  

I have been doing a huge Skyrim playthrough with a huge number of mods, some affecting audio, but none affecting music. I play with no fast-travel so I spend a lot of time riding from one end of the map to another. I was listening to the Skyrim soundtrack recently while studying, and I kept noticing that I would spontaneously think of a specific location/time ingame when a song would play. I looked at my phone and saw the name of the track that was playing was "The Streets of Whiterun", which made me realize that one of the ways Bethesda differentiated the various regions, dungeons, and towns was by giving them their own music.

_When the Skyrim soundtrack came out, Disc 4 was just ambiences.  
https://www.youtube.com/watch?v=DUfvMZuKU8c_
⛰⛰⛰⛰⛰ 

* Why does it work for you?  
 
The songs are all very similar, with the same beats and underlying melody, but each have a distinctive feel. Skyrim was coded to make the tracks seamlessly fade into eachother, so you don't tend to notice the songs transitioning when you leave The Reach and enter Falkreath, for example.

* Would the game be the same without it?

No. Although there are numerous problems with Skyrim's gameplay, the gameworld and environments have a distinctive feel that I find very compelling, if that makes sense. Transitioning the music with the transition in environment was masterfully done, and created strong audio-visual associations.

                                                                       
* The devs for Goose Game were pressured into putting a dynamic soundtrack in their game from fans. How would you react if fans saw a pre-release trailer of your game and began pressuring you to put a feature in a game, whatever its importance?

As long as the fans aren't overstepping the boundary of acceptable conduct with the developer, I wouldn't have a problem with considering the implementation of a feature after getting feedback from a trailer.

Mid-term status:
* Where do you feel you're at with your mid-term?

I think I am in a pretty good spot. I spent more time this week on ironing out bugs, adding models, and more periphery aspects than I initially thought I would this week.

* What is the hardest thing you feel like is still on the horizon?

Implementing the stencils and making the game more structured and less free form will be difficult, which I why I was avoiding it, but I am not worried about finishing.

* Is the scope changing?  If so, can you articulate how at this moment?

As is always the case, I struggle against my urge to add UI and menus, but I think I will be fine as long as I finish the stencil aspect first, and then worry about fluff.


# Devlog Week 5 (Polycount):
### Question: 

Thread: https://polycount.com/discussion/216716/ue4-ww1-environment<br>

What kind of 3D asset did they make?

* They made a WWI trench/fortress with an objective (a flag), detailed objects, lighting, and post-processing

What techniques did they use to make it?

* I don't know what tools exactly, other than UE4, but they used baked lighting and post-processing

What kind of feedback are they getting?

* mostly on the composition of the shots and post-processing. They commented about how to effectively place lights and objects in the scene to draw the eye in certain directions, and what the player should see when they get to that destination.

What was the most important feedback?

* The most helpful comments were based around how the designer should visualize their environment. Instead of critiquing the objects or lighting etc. these commenters suggested feelings like claustrophobia and despair. They suggested that the designer imagine they were physically in the scene and had just turned a corner - what would they immediately see, what was important, and how could the designer emphasize those things.

Write a 100-150 word devlog entry about your midterm project

what did you do last week?

* Last week, I changed the orientation of the gun so that instead of only tattooing on a flat plane, the player now tattoos a round capsule shape. The player can transition between tattooing the capsule and moving on a flat plane. I refined the positioning of the LineRenderer so that it properly rotates with the circular body.

what are you going to do next? do you have any concerns?

* Next I will try to get the player to tattoo a tentacle, and add boundaries to the player's movement so they do not tattoo off of the view of the camera. I am concerned that I will have trouble getting the ink to properly display on the tentacle model because it is an uneven surface.

how do you feel about your progress so far?

* I'm very pleased with my progress and I'm excited to add this to my portfolio.

# Devlog Week 4 (Paratopic):
### Question: 
1. What are some techniques the designers used in Paratopic that you might consider using for your own game?

Doc mentioned that in the beginning of the design process, the team came up with a list of verbs. I think this is a great way to figure out what you want your games to be, both in general and for specific mechanics. I was told to do this in previous design classes as well. By their nature as interactive experiences, video games need verbs that the player can perform. As game designers, we need to delineate the realm of possibilities that we want the player to be able to experience. 

Paratopic’s photography uses familiar FPS verbs and the driving is super intuitive, so we establish a baseline and sense of understanding. Then we start introducing elements that get uncanny.

2. What are some techniques you would avoid?

Brown mentions how he would "feel out" the work he needed to perform as he went through. While I am certainly guilty of working with no concrete plan or strict direction, in general it is a good idea to map out and plan as much as possible, setting goals and deadlines, even if they are vague and low stakes. We saw in the development of SUPERHOT that improvising can lead to scrapping ideas, massive rewrites, and wasted time.

# Devlog Week 3 (A Visit to id Software):
### Question: 
* What's your take on the office that DOOM was created in and its general ambience?

It looks me of a combination of Office Space and Wayne's World. Nowadays the most visible people in game development are all tattooed, bright-haired hipsters on MacBooks, and I love the contrast between that and the nerdy-looking mullet-having texans with their CRT monitors. The contrast is very interesting.

* At 9:36 we get the reveal - Doom in development! What do you notice about John Romero's playthrough/ what he talks about, what he points out, how people react?

In the beginning someone says "that's real 3d," and later tells Romero to point out the enemies fighting each other, which he says is "SO COOL". These are pretty minor gameplay elements these days, but back then it was completely groundbreaking to have graphics and AI like that.

* Anything you can relate to what's happening throughout this video with your own development experiences so far? Conversely, what's completely un-relatable?

I don't think I can ever relate to how crazy it would have been to see doom's graphics for the first time since I was born after Doom's release. Constantly seeing bugs that no one else notices during a playtest is pretty universal to game development.

* What would be your ideal work space and development environment?

Given that I haven't coded in a professional context yet, it is hard to say. I don't like working where I live because I need the separation of space to get me into a head-space where I can work effectively. I would want an office so I can have a dedicated place to work.I think I would like to have an office that isn't a super-cramped cubicle setup so I can move around if I want to. I hate doing the same task in the same place all the time so an office where I can work in multiple places with or without coworkers is ideal. And ideally, there would be at least 1 1990's mullet to every 3 programmers.

# Devlog Week 2 (The Making of SUPERHOT):
### Question: 
* Did anything about the development of SUPERHOT surprise you? Or did the story of this game's development affirm views you already held?

I remembered when SUPERHOT came out as a browser game but I didn't know that the main developer was a flash game dev and that the game was inspired by flash games. Classes like Games 101 don't tend to mention many modern games but I think that is because that class has a blindspot for flash games.

* What's the hardest thing you've had to cut from a game you worked on? (jam / assignment / whatever). How do you feel about the way the SUPERHOT team handled content cutting?

The hardest thing I've had to cut from a game was the sermon minigame from my game "Spicy Boiz". Spicy Boiz was a two player coop puzzle game where the players act as 1 half of a two demon team trying to impersonate a priest so they can send the congregation to hell. There was supposed to be a minigame wherein the players would read an incomplete sermon and each player would then fill in the blanks "madlibs" style. I had written up several branching sermons, each sentence with 5 choices which each lead to a different direction for the speech. Our artist had made complex animations and models, but we didn't have enough time to implement this.

Optimizing can be really helpful for streamlining, but hard cuts need to be made sometimes and it's best to just move on.

* Scenario - It's 2014 - SUPERHOT is still assembling their team and they want YOU. They corner you at some bar in Poland and ask how you want to contribute. Thinking about The Door Problem from last week, what sort of 'role' would you pitch to them? What ideas might you be inclined to bring to the table for designing the game? Sky's the limit.

I would pitch myself as a programmer, because I can program. I have worked on projects that deal with time dilation in a similar way to SUPERHOT, because they were inspired by SUPERHOT, this game you are making that hasn't come out yet. That's right, I am from the future. That's cool right? Hire me please. I need to buy a new flux capacitor for my time machine, so I could really use the money. I came back because all major browsers stopped supporting Flash content, and have I ever told you that flash games were incredibly influential and should be given more respect?


# Devlog Week 1 (The Door Problem):
### Question: 
* Which industry role(s) sound the best and/or worst to you?

Gameplay programmer and AI Programmer. I want to be able to work on systems directly instead of the slightly more boring activities like network programming and engine programming. I don’t really mind doing the boring things, but I find the most exciting things to work on are the one where you can directly see your work ingame.

_That's always been Unity's strength as an engine - immediate feedback, updated in realtime._


* Which role(s) was surprising, boring, easy, hard, cheap, expensive, superfluous, essential ____?

It always surprises me how much of the game design world is just people figuring out how to make games profitable. Video games are an industry and are pieces of software so of course there needs to be people making sure the business doesn’t run out of money. I remember a past teacher of mine once said that half of the (it was either money or time) in making a game is just marketing. 

_This may be true for AAA titles, but for smaller fare, the numbers skew towards development and marketing is more strategically budgeted.  Community support, virality, social media grassroots go a long way, especially if the game is buzzy and/or genuinely innovative.  Also, with smaller titles, the marketing approach of exposure design (devlogs, teaser images, etc), alongside Early Access (if that's part of the rollout) produces a marketing strategy that's more holistic and doesn't compromise development.  This is a longer conversation, follow-up w me anytime on it._

While it's disappointing that so much energy goes into these things that aren't really part of the essence of the game, it's necessary to make sure we are able to release these games.
