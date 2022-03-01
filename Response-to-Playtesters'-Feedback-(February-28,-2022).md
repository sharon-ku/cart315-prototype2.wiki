# Recap of goal

I built this prototype with the hopes of understanding how the playtesters feel about the boat’s movement together with the river environment. With this information, I could develop this game further into a narrative. 

# Overview 

I am grateful that my playtesters provided me with so much insightful feedback. Because of the quantity of information I received, I split my reflection into categories:

### [1) Movement](https://github.com/sharon-ku/cart315-prototype2/wiki/_new#1-movement)
### [2) Mood](https://github.com/sharon-ku/cart315-prototype2/wiki/_new#2-mood)
### [3) Suggestions](https://github.com/sharon-ku/cart315-prototype2/wiki/_new#3-suggestions)
### [4) Next steps](https://github.com/sharon-ku/cart315-prototype2/wiki/_new#4-next-steps)


***

# 1) Movement

## Controls

The side arrow keys or A/D buttons for movement worked well with most playtesters. The turning felt natural and they responded to how maneuvering a boat is not supposed to be extremely responsive, so the way I programmed it makes sense. They thought that the boat weight felt natural.

I found Chip’s comment funny: “The controls felt a little unnatural, but in the way that a canoe is sometimes unintuitive to control, so in that regard it felt reasonably natural that it was a bit unnatural.” His description perfectly encapsulates the motion I was going for. 

## Movement issues & further improvements

All playtesters voiced their frustration and confusion at the slow start due to the boat starting from rest. I will address this by having the boat start with a velocity. 

Cassandra and Étienne said that the boat moved super slow. The game felt long because of that and it made the repeated attempts feel annoying. Since the boat’s speed is relative to the spacing between the rocks, I will decrease the spacing between the scene objects to give the impression that the boat is moving faster.

Angel thought that the rotation was exaggerated compared to the tranquillity of the scene. I will follow up with Angel to see if she can clarify what the “exaggeration” means (if the feeling is caused by how quickly the rotation occurs, or the lack of constraint for the rotation angle). 

Daniel and Angel mentioned a boat collision issue, where the boat capsizes no matter how little the hit against the rock is. Because I plan on introducing a narrative in future iterations, I will eliminate objects that will sink the boat, so this issue can be prevented.

## Rock placement

Playtesters had mixed reactions towards the complexity of the rock dodging. Some playtesters found that stressful, while others found them easy to dodge. During the live playtest, Zi Di could not reach the end (though they came close to it!), which tells me that it probably required multiple tries for other playtesters to reach the end. As mentioned above, I will remove the ability to capsize altogether. The objects could make the boat sway a bit on collision, but won’t cause immediate annihilation.


***

# 2) Mood

## Feel of the environment, space-wise and aesthetic-wise:

These are the words that playtesters used to describe the environment:
* Peaceful, gratifying, smooth
* Relaxed, taking a boat down a scenic route
* Comfortable
* Vibing past the rocks
* Paddling into the sunset: pleasant
* Navigating towards sunset: pretty scene
* Chill, relaxing, like a rock garden
* Most relaxing adventure - loved the mix of action and tranquillity

## Music

Most playtesters found the music to be fitting as it complemented the scene’s comfortable and relaxed mood. Some playtesters mentioned it was loud at first and there was a weird pause between each music loop. I will fix those issues.


***


# 3) Suggestions

## Suggestions for objects and creatures:

The playtesters suggested these objects and creatures that can be added to the environment: 
(the number in parentheses indicates the number of playtesters that suggested the same things)

* Frogs (2)
    * Frogs that hop in when you get close
* Birds
    * Fly off when you approach them
* Water snakes (had to Google what they are)
* Ducks
* Branches
* Fish swimming around, jumping in and out of the water (3)
    * Cause splash effects on the camera
* Animals walking on the side
* Pleasant things that slowly morph from real things to creatures or sights from folklore
* Logs (2)
* Leaves (2)
* Water lilies
* Boats
* Trash - more political
* Banks along the river (2)
* Boots
* Cans


Needed a section for Angel’s suggestions:
“go crazy - maybe it starts with dolphins and then you get aquatic unicorns - let your imagination run free. Oh! An idea could also be, at some point, to have the boat twist on itself but instead of "drowning" you just rotate into another (maybe underwater?) scenery.”


## Places that the boat can travel to:
I compiled a list of hot spots, suggested by the playtesters, that the boat can travel to:

* Countryside
* City
* Garden
* Forest (2)
    * Luscious green forests
    * Lush forest with animals where we can find a companion to follow on the boat (a companion to gather for each location)
* Sunny tropical plains
* Frigid tundras
* Village where you can stop and visit
* Levels based on various river biomes (e.g. bayou, rainforest, St-Lawrence Seaway, desert gulch)
* Landmarks on the sides (e.g. lighthouse), as if the player is working towards it
* Exploration of a peaceful afterlife
* Adding visual interest to the experience and landscape: making the river twist and turn, keeping camera and boat relative to normal of the river


## Narrative:
Each playtester recommended diverging narrative directions. Here is a summary of each:

* Cassandra: cannot fathom that this can be turned into a narrative game but recommended that if I go that path, to have a visual narrative with changes occurring in the environment (e.g. weather, time of day).

* Chip: self-discovery narrative for travelling narrator OR nice environmental experience OR environmental storytelling hinting at micro-stories (coming across beaver dams, or other half-sunken boats, or abandoned shacks by the side of the river)

* Étienne: self-reflection, player is having an inner monologue while navigating the rivers

* Arman: turning into a relaxing river simulator with a greater focus on sound and aesthetics than on avoiding obstacles. A subtle narrative in the background: prompting introspection and meaning created by the user, rather than spoon-feeding a narrative

* Mads: the player is a deceased soul floating towards the afterlife. The soul begins in the mortal world, reliving scenes from it like a fairytale, then the soul enters the spirit world that has a welcoming atmosphere. “Death isn't so scary and it's merely just a passage. Maybe the things in the water are obstructions that link to the music like a rhythm game."

* Angel: could approach the game as the adventure is the journey itself, and it might not need a destination. The narrative could be a merchant travelling around in line with a 'heroic' journey. Rocks as obstacles make sense, though it can head in a more abstract direction if intended. Maybe 'portals' bring the player to alternative dimensions and thus further from their destination, something along the design of the Disney movie 'Treasure Planet’.


***

# 4) Next steps

To further develop this prototype, I will first tackle the minor movement issues (add initial velocity, increase boat speed, eliminate capsizing objects, address exaggerated rotation). From what I gathered, the controls are in general agreement with the type of movement I am aiming for, so I will keep the A/D or left/right arrow keys.

Second, the playtesters all found the mood and music to be relaxing (exactly what I wanted), so I will progress in this direction. I will drop the boat’s capability to capsize.

Finally, in terms of a narrative direction, I am thinking of telling a story through visuals, environment, and music. I liked the idea of having the music be subtly mapped to the objects’ positions (this won’t be a rhythm game though). I don’t have a complete narrative thought out yet, but I have this vivid scene in mind where the scene plunges into nightfall at some point, then lights from a carnival (Ferris wheel, flashing games) are reflected on the water. This inspiration comes from the [train scene in Spirited Away](https://www.youtube.com/watch?v=pznqTTkurvw&t=4s&ab_channel=tzetzat), where the train passes by colorful neon signs. 

I also really like the direction that Mads proposed where the player is reliving their life before heading into the afterlife, but I am keeping my mind open to other possibilities. So Hyang’s performance of [Arirang Alone](https://www.youtube.com/watch?v=zFyndK9VOCk&list=RDzFyndK9VOCk&start_radio=1&ab_channel=KBSWORLDTV) is also a wonderful inspiration that paints the whirlwind of emotions I want the player to go through (gosh her singing is so powerful). I have yet to pinpoint the narrative, though I’m confident that the scene I set up will allow me to create an emotive journey.




