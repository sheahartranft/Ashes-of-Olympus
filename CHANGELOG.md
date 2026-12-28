# Changelog

## V0.16.4 (2026-12-27)

A step on the way to V0.16. Theron, the gods and the soldiers have new skins, equipment and movements; townspeople, places and the interface come later.

- Theron's skin has its relief back: pores, wrinkles, folds, veins, healed scars and nails. The step that prepares figures for the game had thrown it away. Colour, shine and light below the surface follow the place on the body; ash lies on living skin instead of replacing it
- His eyes are sea grey and wet, his resting face scowls unevenly, and stubble, thicker and thinner hairs and a few white ones grow around the beard, which keeps its shape
- His equipment tells where he comes from: a shoulder guard from the bow of the *Halcyon*, ten captains' plates with forty nails, a kingfisher on the buckle, panels like the blades of oars. Old brown bronze that is bright only where something rubs on it
- New twin blades: a hilt cast from a ship's ram, black forged steel, a hand-forged chain
- Everybody walks from recordings of real people: Theron, the soldiers, guards and townspeople, Ares, Athena, Poseidon, Talos and Asterion. Standing feet stay where they are while the body turns and then step; bodies lean into a run; each figure's own length of leg counts
- All 342 posed moves went through a second pass. They no longer halt at every key pose, hips lead and hands follow, and fingers close around the hilt
- Spoken lines move the whole face, sound by sound, worked out from the recordings
- Fixed: while he moved with spear, hammer or scythe, his right hand did not touch the shaft (since V0.15)
- Fixed: cutting a guard in two at the waist could stop the picture for up to a second, because the cloth of the cape lost its body (since V0.15)
- Fixed: the strap over his toes no longer tears, and he stands with the whole sole on the ground
- Soldiers and guards strike, take hits and fall with movements made by animators: three sword blows with a real lunge, two of the heavy ones, six ways to stagger and five ways to die. Shield and sword come to rest on the ground
- Hermes has loose curls and Poseidon wet, heavy hair and beard, both laid strand by strand. Each of them wears a hair colour of his own
- New skins, aged metals and cloth for Hermes, Poseidon, Ares, Athena, the Ker, the drowned and the guards. Ares shows the marks of his wars, Athena wears a new dress and a helmet with a wreath of olive
- Shields no longer cut into helmets, and spears no longer pass through shields or bodies
- Title screen: the version, and a chapter select with 28 places while the game is in development. Chapters have a saved game of their own, and the real one is never touched
- Armour and weapons are drawn with Nanite, which spares time in fights
- Fixed: an invisible wall and a cliff in the garden of the dead, left over from before the island existed
- Fixed: fires in the distance no longer flicker
- Fixed: shrines and the light of weapons no longer paint his skin blue or green in daylight
- Six more automatic checks, 241 in all

## V0.15.1 (2026-12-27, not published)

What the graphics card has to hold, second round. Everything looks as before, except for two repairs:

- A fight holds only the kinds of soldiers who really come in it, and only near its place. The Minotaur loads near his arena, the three giants behind the crack in the sky when it opens
- Options, Graphics, "Ray traced light": off by default now. Unreal's Lumen gives the same picture here without it, and 388 MB of graphics memory are spared
- `Profile-Game.cmd` records frame times, what they were spent on, and memory while somebody plays. It changes no setting and moves nothing
- Fixed: whenever Theron held the chain blades, a single link of chain hung in the air below each hand. The chain now runs from the wrist to the end of the grip
- For the work on the graphics: fixed review pictures that repeat themselves (`Scripts/review-pictures.ps1`), sheets of before and after (`Tools/Content/before_after.py`), a cost report of every character (`Tools/Content/cost_report.py`), and more views in the character studio

## V0.15 (2026-12-27)

The characters are made anew from the ground up. The old ones began as shapes from code and stayed visibly so, however good their skin became. Now every person starts from a scanned human being out of MetaHuman, and every garment, plate and weapon is modelled in Blender as a thing of its own, with a thickness, an inside, rims, seams and wear:

- Theron: a new face with a full facial rig, a body whose muscles come from an anatomical model, skin of grey stone with ash between the muscles, his crimson markings and the scar on his belly. His beard, brows and lashes are single hairs. Shoulder guard with a lion, bracers wound with chain, engraved belt, 24 leather panels over a skirt of simulated wool, greaves and sandals
- Hermes: a young runner after the Apollo Belvedere, with his own face instead of a tin mask, a winged golden band in his hair, a short pleated tunic, a travelling cloak and winged boots
- Poseidon: an old king of the sea after the bronze of Artemision, broad and scarred, with patches of fish scales on his skin, and with shells, coral and barnacles grown into his armour, and a wet mantle
- Ares: black iron and bronze with a crested helmet, a mantle, and skulls on his weapons
- Athena: a pleated dress in several layers, the aegis with its scales, a helmet pushed up on her forehead, spear and shield with the Gorgon
- The Minotaur: a scanned bull's head on a heavy human body, fur made of single hairs, glowing cracks, and a double axe with bulls in relief
- The soldiers of the sea: drowned men with grey-green skin, in bronze and iron that the sea has eaten, with barnacles on it. Line soldier, javelin thrower and brute each have armour of their own
- The guards of the gods: living men in polished parade armour. A line soldier in gilded bronze with a red crest and cloak, a brute in black iron with a barred mask, a javelin thrower in linen armour
- Talos: cast bronze plates with green patina over glowing slag, a furnace with a turning shutter in his chest, one golden vein from the neck to the nail in his heel, and a head after a real Greek bronze
- The Ker: a pale woman under a torn hood, wound in grave cloth, with coins on her rope, claws, and wings of single crow feathers
- Weapons: Emberfangs, Tidespear, Stormmaul, Gravereaper, the weapons of all gods, and those of the soldiers
- Rain makes skin, cloth, armour and weapons wet
- The feet of everybody rebuilt step, lunge and lie as their movements were made. The template's foot placement takes its goals from two helper bones that MetaHuman bodies lack, and had held their feet in one place; its rig now takes them from the feet themselves. Whoever flies or is dead is left alone by it
- Two new checks in the test group Controls: the feet of Theron and of an enemy step while they move
- Armour that flies off in a fight is the same armour that was worn before
- Skirts, dresses and cloaks are simulated with Chaos Cloth, and look right without it too. They stay whole when a hit stops time, when somebody rolls and when the game hangs for a moment
- Three new checks in the test group Fights: the cloth is drawn as it is solved, it goes on from where it was, and stopped time does not throw it
- Everybody breathes, and joints keep their volume when they bend
- Hermes forms his words now that he has a face, and the jaw of Ares moves under his helmet
- A studio to look at the characters: `Scripts/run-studio.ps1`
- Presets for ten fabrics, from light cotton to heavy tactical cloth
- Settings, "Flowing air" (used at Ultra and Cinematic): the air around Theron is solved as a fluid on the graphics card, and it moves his clothes
- Simpler versions of every body for a distance
- A fifth quality level, Cinematic
- Fixed: when the game stuttered in the middle of a wide swing, trident, hammer and scythe could miss an enemy right in front of Theron
- Graphics memory: gods, soldiers and the Ker are loaded when Theron comes within 140 metres of their place and let go beyond 240 metres. Before, all of them stayed loaded for the whole game. The store for textures is 3 GB instead of 4. Ten seconds after a start at 2560x1440 the package held 12.9 GB; now it holds 8.4 GB. In its whole test at 1280x720 it takes 8.0 GB at most
- The game data lies in four parts below 2 GB, so that it can be published. `Scripts/zip-release.ps1` makes one zip of each
- `Scripts/watch-memory.ps1` writes down how much graphics memory a running game takes, without touching it

## V0.14 (2026-12-26)

The fourth god:

- The gate at the head of the stair on the far shore is open. Behind it lies the hill of Athena: a court full of people who turned to stone, a second court in which five bronze discs hand the evening sun on to a locked gate, and a round terrace above the sea, with a temple and her statue
- Athena, Who Saw It Coming, in three phases. She learns: whoever uses one weapon or one spell too often finds it blocked, and gets a quick answer. The eyes on her shield show in which colour. In the second phase the Gorgon on the shield opens its eyes and turns Theron to stone, unless he stands behind a column or behind her. In the third she leaves the shield in the ground, takes the spear in both hands, and spans threads over the terrace that turn into light
- Her end belongs to her own shield
- The prize is her foresight: a parry gives magic back
- A new last scene, and a voice for Helios
- Three pieces of music for her, a voice for her, and the sounds of the shield, the stone and the threads
- Fifteen new spoken lines

The four relics are new. Theron now has them in his hands, and each has its own movement and its own sounds:

- Bow of the Dead Sun: he draws it, and an arrow of light flies off. Held drawn, it gathers light, goes through everybody in its way and bursts where it ends
- Gorgon Lantern: whoever its light falls on turns to stone, from the feet up, with shield and helmet. A heavy blow breaks them and hurts far more. Giants, winged ones and gods are only stunned
- Horn of the Deep: he blows it, and a wave runs out from him on all sides and throws everyone back
- Ferryman's Coin: he flips it and catches it. Half of the health comes at once, the other half little by little

Repaired:

- The music of Poseidon's fight was not marked to repeat, so it stopped after one pass in V0.13

Refined:

- Theron has a new voice, deeper and rougher
- Athena forms her words, and so does Theron: his lips open, close and round with the sound of his voice. Poseidon blinks, and his beard moves with his chin
- For a finishing move the camera swings to Theron's side, so that his back does not hide it, and comes back afterwards
- Close pictures for the conversations with Poseidon and Ares, at the height of the eyes
- The scene behind the camp of Ares shows the sun going down

## V0.13 (2026-12-25)

The third god:

- Where the camp of Ares ends, a stair goes down the cliff to the last quay. There the sea opens from one shore to the other, and the old road lies on its ground, between two walls of water with fish in them
- The sea breathes: four times the walls close over the road and open again. Whoever stands under one of the old gates stays dry
- Soldiers made of water rise out of the ground of the sea, three groups of them, and fall back into water when they are beaten
- Poseidon, Who Holds the Sea, in three phases. Light blows only part him, so it takes heavy ones, or cold, which holds him together. He sends waves over the ground that Theron can jump, lets water shoot up where a ring glows, sinks into the ground and comes up behind Theron, and leaps out of the wall. After that leap his trident sticks in the ground, and he with it. In the second phase his horses of foam run from wall to wall. In the third he becomes the sea: a giant of water behind the ring, whose hand and face can be struck when they lie on the ground
- His end belongs to Theron, and to his own trident. He holds the sea once more, for as long as he is dying. Then it falls in, and Theron has to run
- The prize is his patience: magic flows back half again as fast
- A new last scene on the far shore, for as long as the game is not finished
- Three pieces of music for Poseidon, a voice for him, and ten sounds of the sea

Refined:

- The camera keeps a giant in the picture although only his hand can be struck
- Splashes are made of drops and torn water

Dialogue and voices, after those of V0.12 turned out terrible and hard to follow:

- Almost every spoken line is rewritten in plain words. It now says what happened, who is speaking and what is at stake
- All 94 lines have new voices from a better program, without lowered pitch and heavy echo
- Scenes last long enough for everybody to finish
- The ghosts of the island fall silent when an entrance begins

## V0.12 (2026-12-25)

A new beginning, and a voice for everybody who speaks:

- A new game opens at sea: the Halcyon, the last of forty ships, rows home through the storm with Theron and twenty men. They see the light of Halia. Then the wind stops and the sea begins to turn, and the ship slides down into the vortex. The men have tied their hands to the oars. At the bottom of the sea there is daylight. About eighty seconds, and the jump button skips it
- Theron wakes on the shore of Halia, lying in the sand, and gets up
- The story is new. Theron did not rebel for glory: he asked the gods for the sun, and killed them when they said no. In the second world he drowned young, on a calm day, and that is the whole difference between the two. His daughter Ione lit a lamp for him every night. STORY.md tells all of it
- Theron's own house stands in Halia. Whoever reads the door post there sees his daughter's nine marks, hears what he never told anyone, and leaves a light behind
- After the last fight one window is lit in the town below. It is hers
- New lines for Ananke, Hermes, Ares, the shades of the island and the people of the unbroken hour
- All 79 lines of the story are spoken, by thirteen voices, Asterion among them. Storm, sea and music step back while somebody speaks. "Voices" under Options, Sound sets how loud they are

Refined:

- Dust: a throw or a heavy blow no longer hides the fight behind a brown cloud. It is thinner, tears apart as it drifts, and gives way in front of the camera
- Sparks stay sparks when the camera turns quickly. The motion blur used to smear them into orange squares
- A fire bowl between the camera and Theron gives way, and its flame burns low, so that it no longer hides the fight
- An enemy who is lifted or knocked into the air by a finishing move stays in the picture
- Messages about a fight stand below Theron's feet instead of on him
- Driftwood lies on the beaches instead of hanging a little above them, and Theron's skin is less blue at night
- The entrances of Hermes and Ares are a few seconds longer, so that everybody can finish speaking. The jump button skips them as before

## V0.11 (2026-12-25)

The second god:

- Behind the gate of war at the top of the stair lies the camp of Ares: tents, a palisade, banners, and the last of the city guard. Beyond the tents more than three hundred men of black iron stand in a ring. They close it behind Theron
- Ares, Breaker of Cities, in three phases. First spear and shield: his shield stops light blows, and heavy ones or the chain tear it aside. A thrown spear can be sent back, and his men throw him a new one. Then the great sword, with a leap and three turns that can all be parried. At last he burns, and his men beat their shields faster
- His end belongs to Theron: he kicks the sword out of the god's hands, catches it and uses it. The men of iron kneel
- The prize is his wrath: while Theron rages he carries the sword of Ares
- When Hermes has fallen the sun of the unbroken hour goes down, and the camp lies in red light
- Three pieces of music that follow the phases of the fight, and voices for Ares and his men

Refined:

- The guard goes up in the middle of an attack. It used to wait until the attack was over, so a parry during a combo was impossible
- A new game keeps the old one aside. The title screen can bring it back as "Earlier game", and the two change places
- L3 only locks onto enemies, as The author asked. Photo mode is on P on the keyboard
- In a fight against one enemy the camera stands a little to the side, so Theron's back no longer hides whom he fights
- Hermes: what flies behind his staff and his heels is wisps of light instead of white slabs, blows flash less on white marble, and breaking stone raises less dust
- Gliding: Theron's arms lie stretched along the wings with the palms down, and the blades trail behind him. His elbows used to be bent and his fists stood out in front of the wings
- Fires in daylight throw no shadows, and of the others only the nearest four do

## V0.10 (2026-12-25)

After The author's test of V0.09:

- The three great weapons are new. Each has its own movements, reach and speed, and seven moves of its own. The Tidespear thrusts through one enemy into the next, the Stormmaul staggers with every blow and shakes the ground, and the Gravereaper mows crowds, drags them close and gives back a little life. The move list shows them for each weapon
- Air finishers: Circle ends a weak enemy who is in the air, in a different way with every weapon. The finishers on the ground differ by weapon too
- The four spells are rebuilt: three rings of fire that leave the ground burning, a wave of ice that freezes, lightning that jumps from one enemy to the next, and six of the dead who hunt and heal. Each costs magic, which comes back by itself, faster with blows and blue orbs. The character menu says what each does
- Blood, and limbs and heads that come off with a deadly blow. An option turns both off
- The world is alive: goats on the slopes, gulls, crows, doves, butterflies, fireflies, crabs, fish and dolphins. They flee from Theron. At night one hears crickets
- People live in the unbroken time. They talk, trade at market stalls, pray, carry jars and sit in the garden, until they see Theron. Then they stare, drop what they hold and run
- The dead of the ruins still stand where they lived. They turn to Theron, say a line and fade
- Looking around quickly no longer sets off an evade by accident
- Rain falls in every direction. Its drops used to drift to one side of the camera, so it seemed to stop when one turned around
- The tops of rocks are closed
- The rumble is longer and stronger, and it stays on the PS5 controller when DS4Windows is running
- Theron leans into his runs, back when he stops, and into his turns, and his heels raise dust when he stops hard
- Every blow jolts the body it hits, also those of brutes and of enemies who are about to strike
- Fixed: whoever changed the weapon and ran off at once slid along in the standing pose
- Fixed: the jumping number of the hit counter halted the picture for about 20 ms now and then
- Fixed: whoever was moved elsewhere while standing on something that turns could fly hundreds of metres into the air
- The bars and the name of the spell keep their distance from the edge of the screen, and the names of the weapons no longer cover spoken words

The first god:

- At the end of the unbroken hour Hermes waits on a crossing between the two times. He cannot be hit while he runs. A parry, the chain, or a blow that breaks the stone he sits on brings him down
- He steals Theron's magic, sends images of himself, and takes Theron from one time into the other in the middle of the fight
- His sandals are the prize: one dash in the air with every jump

## V0.09 (2026-12-25)

- The story goes on behind the wound in the sky: Theron steps into the Greece that never fell. It is the same temple, on the same rock, whole and in sunlight, with golden colossi along the way, painted beams, banners, a garden, cities on the hills across the sea and the mountain of the gods on the horizon
- Tears in the air lead from one time to the other and back. What stops Theron in one time can be passed in the other: doors that are shut from inside, a wall that a tree has had centuries to grow over, and a bridge that lacks its middle
- An olive can be planted in the sunlit garden and climbed, grown old, in the ruin
- The hand of a giant sundial falls under heavy blows and lies as a bridge
- New enemies: the guards of the gods. They wear whole bronze, red crests and cloaks, hold their shields close together, and dissolve into light when they fall
- Six new fights, three shrines, chests, words on stones and two new scenes. The ending of V0.08 is now the way into this part, and the story has a new ending
- Two new pieces of music, one for walking there and one for fighting, and the sound of birds and cicadas
- Fixed: after a defeat inside the line that starts a fight, that fight did not start again

## V0.08 (2026-12-25)

- A bronze statue stands before the bridge to the temple. When the last of the drowned has fallen there, it wakes: Talos, eight metres tall, with a furnace in his chest. His fists shake the ground, his arm mows low over it, he throws rocks at whoever keeps away, and later he opens the furnace
- Hard as he is from the front, one vein runs down his back to a nail in his right heel. Blows there do more than twice the harm. The nail is also his end: Theron tears it out with both chains
- The bridge rises when Talos has fallen. A saved game from beyond the bridge counts him as beaten
- Theron's face moves. He blinks, narrows his eyes when enemies are near, bares his teeth with a blow or a wound, and opens his mouth when he shouts. He has teeth, gums and a tongue now
- Theron's skin has fine pores and creases, and keeps its stone grey beside bright fires
- Hoplites and throwers carry the shield properly on the forearm. Before, their fists stuck out through it
- Dark flecks no longer show on skin and armour at some angles

## V0.07 (2026-12-24)

- The drowned fight like soldiers now. They have their own sword blows, march with the shield up, step aside, run, catch blows on the shield, reel and fall, instead of the punches and rifle poses of Epic's template
- Hoplites sometimes strike a second time right after the first
- The brute carries his blade on the shoulder. He smashes it into the ground, which shakes, or sweeps it wide
- A dying soldier drops his weapon
- Theron's own wounds and his fall have new movements too
- A new game asks for the challenge: Mortal, Hero or Titan. It can be changed in the options at any time
- A new enemy flies: the Ker, a hooded spirit of death with black wings and claws. She circles out of reach, dives at Theron, and drinks from fallen soldiers to heal and strike harder. She waits at the graves, the tombs, the theatre, the lighthouse and the bridge
- Theron's chain catches her: Circle throws the blade, tears her out of the air and slams her down before his feet. The button shows over her while she is within reach. A parry or a blow during her dive brings her down too
- Weakened enemies end in more than one way with Circle. Hoplites and throwers are run through, or pressed overhead and slammed down, which staggers whoever stands close. The brute loses his footing first and then both blades fall on him. The Ker loses her wings. The camera comes closer, unless cinematic cameras are off
- A held guard, a fall and other poses that should last no longer drift back to standing
- The Funeral Games: a round floor in the southeast valley, between the old grove and the lighthouse, with three trials that can be fought as often as one likes. The Torch Race runs against the clock, the Dance of Shields counts the blows that land on Theron, and the Pankration counts the enemies he ends by hand. Each gives bronze, silver or gold, red orbs the first time a rank is reached, and a relic for gold
- The map page lists the trials with the best rank in each
- Theron and his enemies keep a faint moonlit outline in the dark, where they were black shapes before
- Louder heavy swings, shouts and shrieks of the Ker, which drowned in the noise of a fight
- Trigger resistance on the PS5 controller: R2 clicks when there is enough magic for a spell and goes slack when there is not, and L2 has a light click. It can be turned off under Controls
- Soldiers step around low stones and corners instead of pushing against them. One who still cannot reach Theron for some seconds sinks into the ground and rises near him, so a fight can always be finished
- Theron no longer catches on the worn lip of a step, as he could on the lighthouse stairs. He climbs over it by himself
- Fixed: the packaged V0.06 lacked the new bodies of the drowned, so its soldiers were still bare training figures. They are in this package

## V0.06 (2026-12-24)

- Level 1 begins on an open island west of the temple: a drowned village, a harbour with a wreck, a theatre, tombs, a lighthouse, a cistern, a hill of winds, olive groves, graves and a cove. The causeway, forecourt and temple of the earlier versions are its boss area now
- The bridge to the temple stays shut until three seals are found. Each lies behind its own puzzle: bells in the theatre, statues at the tombs, and a flame carried up the lighthouse. Levers, winds and a cistern open more ways, chests and relics
- The pause menu has a map, and the places Theron finds are marked on it
- A new enemy throws javelins from a distance. They can be blocked, and a timed guard sends them back
- Theron swims around the island. Square dives, X rises or leaps out of the water, R1 darts forward. A sunken fleet, a drowned shrine and a chest under the cliffs wait below. The sea by the temple is still deadly
- New bodies for the drowned (missing in the package of this version, see V0.07): a hoplite in an eaten bronze cuirass, a lean javelin thrower hung with weed, and a swollen brute with one great shoulder guard. Dead skin with barnacles, algae and cold light in the veins. Before, they were bare training figures with a helmet
- The controller rumbles with blows, guards, wounds, landings, splashes and chests. It works directly on PlayStation controllers, over cable and Bluetooth, and on Xbox controllers. The options turn it off
- Every button can be chosen in the options, for the controller and the keyboard. Hints, combos and the move list show the chosen ones
- Theron has a voice: he shouts with hard blows, now and then with quick ones, when he is hurt, when he falls and with Wrath. Its volume is in the sound options
- The drowned rise one after another, and their bodies are loaded before the first fight, so a fight should no longer begin with a stutter
- Footsteps crunch on sand and earth, and soldiers can be heard walking, so nobody comes from behind unheard
- Leaves and branches between the camera and Theron fade away
- Place names, spoken lines and hints no longer lie on top of each other
- The engine's red notes for developers no longer show in the packaged game
- The sea has foam and lighter crests
- The music is played by recorded instruments now: strings, horns, trombones, tuba, harp, hand drums and anvil. A pipe joins the lyre while exploring. The far choir is still computed
- Left and right evades follow the right stick again. Only up and down stay reversed
- Light swings can be evaded out of
- Lock-on, as The author asked: L3 locks onto an enemy, the D-pad switches to the next one on the left or right, and L3 again lets go. Attacks, guards, grabs and magic go to the locked enemy, the camera keeps both in view, and when the enemy falls the next one nearby is marked. L3 opens photo mode only when no enemy is near

## V0.05.1 (2026-12-24)

- Evades are real rolls now, forward, back and to both sides. Theron turns the rest of the way himself and faces the fight again as he gets up
- The right-stick flick evades the opposite way, as The author asked. Two switches in the options reverse it again, one for up and down and one for left and right
- An evade is a little longer and hits pass through for longer (0.42 instead of 0.34 seconds)
- New effects for blades, hits, armour, guards, steps, stone, pots, magic, the drowned and Asterion, layered from public-domain recordings instead of computed

## V0.05 (2026-12-24)

- A title screen with Continue, New game, Options and Quit, and options sorted into pages for graphics, sound, handling and screen
- An opening scene, a scene when the gate opens and an ending. The words are shown as text; there are no voices yet. The jump button skips a scene
- The way on behind the temple: a court with a new fight, a gate that opens when bronze mirrors lead the moonlight to its eye (R1 turns a mirror), a broken way over the sea with a swing and jumps, and the last fight
- A tear in the sky with giants behind it
- Deep falls put Theron back on the last safe ground instead of leaving him among the rocks
- Fixed: in V0.04 the fight in front of the temple had no enemies

## V0.04 (2026-12-24)

- The first boss: Asterion, a four-metre minotaur in bronze armour with a great double axe. He bursts out of the bronze bull at the end of the hall
- Three phases. At two thirds of his health his shoulder plates break off and soldiers join him, at one third his breastplate goes and he brings lightning, leaps and a whirl
- Cold sparks mean his axe can be caught with a timed guard. Red means dodge. The shock of his axe on the floor can be jumped, and a charge into a column breaks the column and dazes him
- At the end he kneels, and Circle executes him. Left alone, he rises again
- An entrance filmed with its own camera. X skips it, and turning off cinematic cameras leaves it out
- Six columns in the hall that only he can break. They stand again when the fight restarts
- Sound: about 70 original effects for blades, blows, armour, stone, magic, the storm, the fires and the minotaur, with a long echo inside the temple
- Music: seven original pieces. It follows the fight, and each boss phase has its own version in the same time
- Volume, music and sound effect levels in the options
- A soldier can no longer start inside a column and fall through the floor

## V0.03.3 (2026-12-24)

- A storm: rain that grows heavier toward the temple, lightning out at sea, wet stone, and puddles that mirror the fires. The options menu can turn the lightning flashes off
- Painted amphorae and grave stones that shatter into their own pieces when a blade, a slam, an enemy's swing or a thrown body hits them. Each gives a few red orbs
- Dust from slams and broken things, and embers over the fires
- Better marble: dark runs from centuries of rain, lichen in the cracks and on the ledges, and no more equal cracks on every block
- A soldier's first swing now reaches Theron. It always stopped about 15 cm short

## V0.03.2 (2026-12-24)

- New button layout, as The author specified it: see the README. The right stick dodges with a flick, and a slower push still turns the camera
- Four weapons with their own magic: Emberfangs, Tidehooks, Thunderheads and Soulreapers. The D-pad picks one, L1 + X switches in the middle of a combo
- Grabs: throw a healthy enemy, finish a weakened one. A circle marks enemies that can be finished
- Six named combos: Plume of Prometheus (Square, Square, Triangle), Spirit of Hercules (Triangle x 3), Valor of Hercules (Square x 6, Triangle), Olympic Ascension (hold Triangle), Cyclone of Chaos (L1 + Square) and Rampage of the Furies (L1 + Circle). The last two also work in the air. The light chain is now six slashes long, and quick presses are remembered
- Five more aerial moves: Falling Helios (Triangle), Orion's Harpoon (Circle near a launched enemy), Apollo's Offensive (L1 + Triangle), Lance of the Furies (hold L1 + Triangle) and Hermes Stomp (Square). They replace the three air slashes and the dive
- A combo tracker on the right: hits, damage, the buttons of the current chain, the combo it leads to, and a rank from 12 hits up. Every tenth hit gives 5 red orbs, and being hit ends the count. The options menu can hide it
- Weapon specials on L1 + Square, Triangle and Circle add the weapon's own effect. Four relics on L2, and Wrath on L3 + R3
- Double jump, gliding on ash wings, and swinging from iron rings to two new islands
- Chests, red orbs, and weapon and relic upgrades
- Pause menu, options, character menu with a move list, photo mode, and a save that is written after each fight and chest
- Buttons on screen follow the controller in use: PlayStation shapes, Xbox letters or keys
- A new Theron, built from The author's description: bald, stone-grey, crimson marks, one great bronze shoulder guard, chained bracers, engraved belt, patterned leather panels, greaves and sandals. He stands wide with his head lowered
- The temple stairs are smooth to walk on. A slow walker could get stuck near the top
- Calmer firelight, and chains and blades that the upscaler can follow, to stop surfaces flickering

## V0.03.1 (2026-12-23)

- Pressing only attack no longer wins the fights safely. Swordsmen recover faster, commit to a swing earlier, and strike back when hit repeatedly
- A curved mark points at attackers outside the view: blue can be blocked, red must be dodged. An unseen enemy waits until nobody else is attacking
- Each death in a fight makes its enemies hit a fifth softer, down to half
- The picture no longer smears when Theron returns after dying
- Faster at 4K: about 9% on the causeway
- A bot plays the whole level and reports frame times and hits: `Scripts\run-playtest.ps1`

## V0.03.0 (2026-12-23)

- Theron has his own body: The Emberbound, look B from the concept renders. Ember cracks, sun tattoo, scars, chest strap, shoulder armour, belt and greaves
- The kilt, leather strips and half cloak are simulated cloth. The beard, brows and crest are strand hair
- The cracks in his skin flare while he attacks
- The kilt covers his legs in every attack
- After a respawn the camera jumps to him instead of racing across the level
- `Scripts\run-portraits.ps1` photographs him standing, running, dodging, blocking and being hit

## V0.02.2 (2026-12-23)

- The right stick's up and down are reversed. The choice is saved, and mouse look is unchanged

## V0.02.1 (2026-12-23)

- PlayStation 4 and 5 controllers work directly, over USB or Bluetooth, without DS4Windows
- Original attack, guard, knockdown and charge animations, posed in code
- Four-hit light chain, spin after a slash, and lunges that reach nearby enemies
- Air combat: launcher (light, light, heavy or block + heavy), three air slashes and a dive
- Enemies hit harder and faster, attack in larger groups and charge behind their shields; bigger waves
- Enemies no longer fail to appear when their spot has no floor

## V0.02 (2026-12-23)

- Chained crescent blades: three-hit light chain, heavy slam and spin
- Dodge with a safe window, block, timed parry, stagger, death and return
- Two enemies, a shielded hoplite and a brute whose blows cannot be blocked, in two temple encounters
- Hit pauses, camera shake, sparks, blade trails, health bars and a controls hint
- Automated combat checks for the project and the packaged game
- Setting to turn cinematic cameras off, saved with the other options. Console command until the menu exists: `SetCinematicCameras 0`

## V0.01 (2026-12-23)

- Unreal 5.9 C++ project with game and editor modules
- Third-person movement with sprint and jump, and return to safe ground after a fall
- Follow camera with collision and auto-centring, plus vista and fixed-angle camera zones
- Mesh generator for the temple kit, and a script that builds the materials and level
- Playable level "The Drowned Temple": causeway, Doric temple, ocean, colossal chained sword, statues and braziers
- Automated tour that captures screenshots and checks the walk into the temple
- Build, launch and packaging scripts
