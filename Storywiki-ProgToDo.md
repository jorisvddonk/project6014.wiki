# Programming TO DO list #

The following list is a reminder of the different programming elements that are not in the original SC2 code and that we need to add to bring Project6014 alive.  Each of these element can be coded as a separate small project by any volunteer coder. If you are interested to try and code any of these, contact the lead programmer and give it a try!

### New Map & Hyperspace effects ###

The map in P6014 will be different from the original game (either extended, or multiple maps if we use wormholes and dimensions, etc). In addition, the arrival of the [Nnngn](Storywiki-Nnngn.md) in our galaxy means major disruptions, novas, black holes and other weird phenomenon arriving at the edge and moving slowly toward the core.

  * Code new map with new stars. Code the map in the past, too.
  * Test how navigation in orz space can be impacted with different physics
  * Implement a different color scheme for different [Dimensions](Storywiki-Dimensions.md)
  * Wall of disturbance at the edge of hyperspace. Ships explode if they reach this disturbance. The look should also look scary, some sort of pulsating and moving edge looking like a wall or some sort of norther light effect? This wall would be moving very slowly, by a few stars every month or so (the exact speed would be adjusted during game balance so that the disturbance becomes more threatening as things are shaping up at the end with the Lurg and we get to the final game). Also, if we assume the activated rainbow world can shield the galaxy, then each activated rainbow world would push back the disturbance. Any star caught in the disturbance will lose all their planets, which must become debris field etc. Any races' home planet located inside the disturbance become extinct (except for the few remaining ships outside home, as per the story needs).
  * Special conditions on various systems (such as the presence of alien homeworld or rainbow worlds) now changes the starmap and can be seen directly on the starmap (once discovered) if you activate this option while browsing the starmap.


### Playing as Zelnick or Talana ###

In P6014, it will be possible to play as either Zelnick, the original male player, or Talana, the female syreen. At the start of the story, Zelnick and Talana are dating and traveling together. The other person in the couple may intervene at some key point in the story by talking to the player for hints, complaint, couple fights or some other interesting development.

  * Global variable to remember who you play
  * Scripted conversations must have an additional condition based on this global variable, since several conversations or even conversation lines will be impacted
  * If Zelnick or Talana are a "device" you can use in your inventory to have conversation with the other person, this has to be coded too.
  * Any other impact on programming?


### Special crew members you can talk to ###

  * A new menu has to be added in the game interface to request a conversation with some of your special crew. This can include your [Taalo](Storywiki-Taalo.md) ship, your spouse Zelnick or Talana, and possibly some other special crew based on the story as it unfolds.
  * A com graphic is to be designed for each special crew member, just like any other conversation. The typical conversation interface is used. The conversation triggered should be context sensitive, so depending on where you are and what you have done in the story, the conversations might be different.
  * If one of your special crew member wants to talk to you about something, but it's not critical to the point of having a forced cut scene, it might be interesting to have that menu option highlight and blink, letting you now that someone wants to talk to you. If you pick that menu option, then the next menu shows your crew members and the one who wants to talk to you would blink.


### Change to menu and interface ###

  * A new menu has to be added in the game interface to request a conversation with some of your special crew. This can include your [Taalo](Storywiki-Taalo.md) ship, your spouse Zelnick or Talana, and possibly some other special crew based on the story as it unfolds.
  * The status board of your ship has a time indicator since the passing of time is of great importance.  It also serves as an indicator when you are in the past as it would then show "??????" or something like this. We will have to find a way that we can differentiate from when we are in hyperspace, truespace, the past, the present, lurg space, orz space... etc.
  * Added Starpedia menu entry allows you to browse your databases. Databases item gets filled up as you discover stars, new technologies, races, etc.
  * Mouse support. Added mouse support for certain actions - mostly on the starmap. As things are explored, the database gets completed, allowing you to know:
    * If a star has been explored or not explored (your ship has entered the star system at least once during this era)
    * Number of planets (counts the number of planet for you)
    * Total mineral scanned (counts the sum of all minerals scanned but not yet collected on the surface of all star's planets)
    * Total bio-data scanned (counts the sum of all minerals scanned but not yet collected on the surface of all star's planets)
    * Homeworld (display the name of a race here if it's the homeworld of a race, after you have discovered it)
    * Rainbow or not (tells you if a rainbow world has been seen here)
    * Special (tells you if a device is located there or any other special condition, providing you have discovered it first)
    * A symbolic map of the star system can be opened to show the star and each planet. You can then hover over each individual planet to check the individual status with the above information (mineral scanned, bio scanned, homeworld race, rainbow, special devices) per planet.
  * A new menu item allows player to browse his journal. Clues are automatically entered there. Conversation can be replayed from there. Manual notes can be taken.

### Lander & planet surface ###

  * Mineral ore now shows different graphics for each kind of mineral on the planet surface, in addition to different sizes.
  * Planets have an increase set of hazards requiring additional lander technologies: blizzards, wind, deep oceans depth (pressure), Lava, ranged-attack life forms.
  * Possibility to mine rare gas in gas giants using some sort of technology researched from Slylindro.


### Star bases ###

  * Star bases all around the map (from different non-hostile races) now offer a trading station for fuel, selling or buying minerals, etc. These traders can be melnorme or druuge depending on story and alliances. Each star base will have different values on different minerals depending on what's most valuable for that culture, enabling trade  in the game. The Taalo ship will also require minerals to "eat" and remain alive.
  * Some special Star base will offer special items in the menu such as R&D with the corridor 9 science team or can manufacture certain precursor technology on Unzervalt at Vela.


### Combat ###

  * 360 degree combat
  * Taalo ship as a battlestar, automated AI adds features to player controlled ships
  * Refitting Taalo battlestar. New devices to code with effects.
  * 3-way or 4-way combat with up to 2 battlestars and 2 ships; and player controls only 1 of 4.



