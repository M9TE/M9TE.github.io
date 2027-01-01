Hello Neighbor: Gorilla Tag - itch.io upload

Upload this ZIP as an HTML project with browser play enabled. Keep index.html and the models folder at the ZIP root.

Updates: low-profile Nick avatar visible in VR; the Neighbor uses a forward field of view and line of sight before chasing, and investigates the last place he saw you.

Movement fix (Gorilla Tag locomotion):
- The house used to float 6.4 m above the yard on its basement stairwell. It now sits at its real floor level; the yard is 0.42 m lower so the porch steps meet the grass, and the doors and cupboard stand on the porch/yard.
- VR is 1:1 with your room (local-floor): moving 1 m in your room moves you 1 m in the game.
- Movement follows Gorilla Tag's open-source GorillaLocomotion: sticky hand spheres, the body moves opposite to the hand, two-hand averaging, a head collider that can't go through walls, and jump velocity from the last ~8 frames of motion (x1.1, max 6.5 m/s). A stuck hand pulled more than 1 m away unsticks; the arm reach limit is 1.5 m.
- Hands are drawn where they touch (they stay on surfaces), with haptic taps and a tap sound.
- Collision uses exact sphere-vs-mesh tests through three-mesh-bvh (loaded from jsDelivr like three.js).
- Getting caught in VR restarts automatically after 3 seconds, since the caught screen can't be clicked in the headset.

Playing on itch.io:
- itch.io is HTTPS, so the secure-origin requirement is met.
- The start screen has its own ENTER VR button (the corner buttons used to be hidden behind it).
- If the Quest Browser blocks VR inside itch.io's game frame, the start screen says so and shows OPEN GAME IN ITS OWN TAB. Tap it, then press ENTER VR in the new tab.

Be the Neighbor (new mode):
- In VR press the 3 lines button (or Y) and press "Be the Neighbor".
- "Quick play" puts you with other players, or starts a new server if nobody is playing. The list shows everybody's servers: how many players, and how long the round still takes. "Private server" is only for friends: they press "Join with a code" and type your code. The normal game's lobbies and these servers stay apart.
- Rounds: at least 2 players. First a minute to look round, then somebody is the Neighbor (everybody gets a turn). A round is 5 minutes, or until the basement is unlocked: then every gorilla gets 250 Keys.
- As the Neighbor: left stick walks, push it in to run, right stick turns. Trigger catches who is in front of you, opens doors and looks in closets. A jumps, and climbs through a window you stand at. Or hold a window frame with grip and pull yourself through. Only he can break glass by jumping. Gorillas have no jump button: throw something through the glass, then swing through the window with your arms.
- To stop: menu, "Be the Neighbor", "Leave this server".

Gorilla height (update):
- Like Gorilla Tag, the game ground is above your real floor, so you can walk standing (or sitting) without bending down. The game reads your height from the headset and puts the ground where your gorilla stands on it (STAND_EYE in index.html). There is no setting for it. If it ever looks off, stand up straight and recentre (hold the Meta button). Head and hands are shifted by the same amount, so hands and view always match.

Gorilla body (update):
- In VR you have a low-poly gorilla body: furry torso and belly under your head, short legs, and two-jointed arms with elbows that run from your shoulders to your fists. The arms end where your hands stick, so they stay planted on the ground and walls.

Neighbor AI and doors (update):
- The house has a navigation map built at load time from the real house geometry (floors, stairs, doorways). The Neighbor plans a path through doorways and stairs instead of walking straight into walls, and re-plans if he gets stuck.
- He patrols rooms on the ground floor and only occasionally goes upstairs (about 1 in 8 patrol stops). He still follows you up the stairs if he is chasing you.
- When he loses sight of you he walks to the last place he saw you, looks around, then goes back to patrolling.
- Fredbear mode: Fredbear always knows where you are and walks to you along the same paths (Walk animation, no running).
- Doors are hung only in the house's real rectangular doorways (front door, side door, room doors and the basement door). The rounded archways stay open. The Neighbor and Fredbear open doors that are in their way.

Mr. Peterson model (update):
- The Neighbor is now models/hello_neighbor_mr_peterson.glb with its own animations: Idle, Walking (speed-matched), RunAttack while chasing, and LookAround while searching or waiting. The old hello_neighbor_pc.glb is no longer used and is left out of the zip.

Doors, windows, kitchen and sound (update):
- Every door uses the new door model (hello_neighbor_old_door_remake.glb). The front door is the double door (hello_neighbor_double_door_remake.glb).
- Each door has its frame from the model. The frame laps over the wall opening on every side, so there is no gap to see through around a door.
- Window holes have the new window model (hello_neighbor_2_window.glb) with glass. The windows reach into the wall on every side, so there are no gaps. The small transom over the front door and the small upstairs front window get a plain framed glass pane.
- The kitchen set (kitchen_set.glb) stands against the outer wall of the left wing. It is solid, and the Neighbor walks around it.
- The Neighbor is a bit faster: patrol 1.6 m/s, searching 2.8 m/s, chasing 3.9 m/s.
- Sound effects for doors, the "spotted" sting and hiding are generated in code. Sounds are positional (louder when near, left/right by direction).

Audio, jumpscare and visuals (update):
- The sounds folder holds your audio: walk_wood_left/right.ogg (the Neighbor's footsteps, alternating; Fredbear uses them deeper with a metal clank), chase.mp3 (loops from the start whenever a chase begins, fades out after), caught.mp3 (the jumpscare), and ambience_evening.ogg (loops; full volume outside, quiet and muffled when you're under the roof). To swap a sound, replace the file with one of the same name.
- Jumpscare: when you're caught, the Neighbor (or Fredbear) lunges into your face for a moment before the caught screen.
- New yard: detailed grass texture that doesn't visibly repeat, grass clumps, a stone path, layered pine and leafy trees, bushes along the front, a picket fence around the yard, a gradient sky with sun glow, and a distant tree line. The tree that stood inside the house is gone; all trees are clear of the house.
- Sharper textures on the house and models at angles (anisotropic filtering).
- Windows added to the last empty holes: two in the porch wall and the broken stained-glass hole on the right side.
- Kept fast for Quest: trees are merged into a few meshes, and the ground and sky are drawn after the house, so pixels hidden behind it aren't shaded.

Nicky's house, the street and evening (update):
- You now start inside Nicky's house (models/hello_neighbor_nickys_house.glb), across the street from the Neighbor's house. His front door faces the Neighbor's gate.
- The street has asphalt with lane markings, sidewalks and curbs, and street lamps with glowing bulbs.
- Safe across the street: the Neighbor (and Fredbear) will chase you out of the yard and into the street. Once you're past the far curb, on Nicky's side, they give up and walk back to the Neighbor's house. They can't see you over there either.
- Evening look to match the ambience: sunset sky with drifting clouds and a sun glow, warm low sunlight, and trees and grass on Nicky's side too.
- The evening ambience is about twice as loud outside, and still audible (muffled) indoors.

Furnished house, daytime and hills (update)
-------------------------------------------
- Rooms in the Neighbor's house (ground floor):
  - Kitchen (front right): counters, fridge, sink and stove along the walls, the corner counter, and the red table with six chairs.
  - Living room (middle room, with the basement door): blue sofa on the left wall, TV on a stand in the corner by the window, armchair.
  - Bedroom (left wing): bed against the wall, bedside dresser, second dresser, armchair, lots of pictures.
  - Back rooms and upstairs: sheet-covered furniture, dressers, stools.
- Small things (bread, milk, cups, vases, books, family photos, TVs) only sit ON furniture.
- Hanging lamps in the rooms; oval pictures on the walls.
- Big furniture is solid: you bump into it and can climb it, and the Neighbor walks around it.
- Your broadleaf tree model is now in both yards.
- Daytime: blue sky, white clouds, bright sun.
- Low rolling hills all around instead of the cone "mountains", blending into the grass.
- Your own grass texture: put grass.jpg (or grass.png) in the textures folder and it is used automatically.
- The empty window hole at the back of the house now has a window.
- The ambience is still the evening recording you sent. Send a daytime one if you want it changed.

Living room, bathroom, cars, fences and dirt path (update)
----------------------------------------------------------
- Living room (middle room, basement door): laid out like your reference photo, using your models.
  - Blue sofa on the left wall, facing the room.
  - Round blue rug in the middle.
  - TV on a stand on the right wall by the window, turned the right way round (screen facing the room).
  - Boxes next to the TV.
  - A wardrobe beside the door, and lots of pictures on the walls.
- The living-room wardrobe is a second hiding place (trigger next to it, same as the porch cupboard).
- Bathroom (tiled room at the back right): bath, toilet and sink.
- Cars:
  - The red car is the Neighbor's, parked beside his house on a dirt driveway.
  - The yellow car is Nicky's, in his driveway.
  - Both are solid.
- Fences (your fence model):
  - Around the Neighbor's whole yard.
  - A front-garden fence in front of his house, and the same in front of Nicky's house.
  - There are gaps for the paths and driveway.
- Dirt path from the Neighbor's porch to the street instead of the stone path.

Multiplayer lobby and tree update
=================================
Trees
- The old pointy pine trees are gone. Every tree is now your leafy tree model,
  including new ones in the spots where the pines used to be.

Multiplayer (first version)
- Press ENTER VR (or start the game on desktop) and you are put straight into the
  public lobby. Everyone in the lobby plays in the same world: you spawn at Nicky's
  house and can see the other players as gorillas with name tags above their heads.
- Up to 8 players per lobby. If it is full you go to the next one (public-lobby-2, -3, ...).
- There is one Neighbor (or Fredbear) for the whole lobby. One player's game runs him
  and everyone else sees the same one. If that player leaves, someone else takes over
  automatically. He chases whichever player he sees, and gives up on anyone who makes
  it across the street.
- Doors and Fredbear mode are shared: open a door and everyone sees it open.
- When you get caught, everyone sees "<name> was caught!". The Neighbor goes back to
  patrolling, and you restart at Nicky's house while the others keep playing.
- How it connects: players link up directly (WebRTC peer-to-peer). Public relay servers
  are only used to find each other. No server of your own is needed, so it works on itch.io.
  Some strict networks (school/work Wi-Fi, some mobile hotspots) block direct
  connections; then you just play alone. For the APK version a small dedicated server
  would be more reliable, and that's where create/join lobby screens can go.

URL options (add to the game address)
- ?name=Bob      your name tag (otherwise you get a random one, saved for next time)
- ?net=off       play alone, no multiplayer
- ?net=local     test multiplayer with two tabs on the same computer (no internet needed)

Key, lock, drawers, closets and the street (update)
===================================================
The basement key
- The basement door now has your padlock on it and is locked.
- The key is upstairs in the little room on the left (the kid's room, right under the
  hole in the roof): it is lying on top of the chest of drawers.
- Reach for it and press a trigger (or squeeze the grip) to pick it up. It stays in
  that hand. Touch it to the lock on the basement door: the key turns, the lock drops
  off and the door swings open. If you get caught while carrying it, it goes back
  on the chest of drawers.
- In multiplayer everyone sees who is carrying the key, and when one player unlocks
  the door it is unlocked for everybody.

Drawers
- The chests of drawers (your drawer model) have 4 drawers each. Reach to a drawer
  and press a trigger to pull it open or push it shut. Most have random stuff inside
  (books, socks, cups, toy cars, balls, remotes, soda...), some are empty.
- There's one in the kid's room, two in the downstairs bedroom, one in the side room
  downstairs and one upstairs on the right. Drawers are shared in multiplayer.

Hiding in closets
- Walk up to the wardrobe in the living room or the cupboard in the front yard and press
  the RIGHT trigger: you are put inside it and see out through the gap between its doors.
  Press the right trigger again to step back out in front of it.

Rooms
- Kid's room (upstairs left, under the hole in the roof): the tall bunk bed, the chest of
  drawers with the key, the bear rug, the shelf, the guitar, a chair, a basketball and toys.
- Downstairs bedroom: your new bed, plus chests of drawers with the vase and photo on top.
- Living room: the TV now stands on the TV table (table_tv_act_1).

Doors and windows
- Every door is your new door model, and the front door is a single door now that fits its
  frame. Frames still overlap the walls so there are no see-through gaps.
- Windows were added where the house had walls without any: two upstairs at the back,
  one high on the right side, and two on the long back wall downstairs.

Outside
- The fence row along the street is gone. Both houses now have one fence all the way
  round, with a gate where the path goes through.
- The bushes are gone.
- Eight more houses (your houses model) line the street, four on each side, lined up with
  the Neighbor's house and with Nicky's house.
- The street goes on over the hills in both directions, with your street lights along it.
  You can walk up the hills now too.
- The evening ambience is much louder (about 10 times louder outside, still muffled indoors).

Menu, multiplayer catch, house fixes, sounds, throwing (update)
================================================================
Main menu
- Pick SINGLE PLAYER or MULTIPLAYER first. Then the ENTER VR button shows up.
  Multiplayer puts you in a lobby when you enter VR; single player never joins one.

Getting caught
- Single player: the Neighbor's jumpscare, then you, the Neighbor, the key, the drawers,
  the windows and the things you threw all go back to the start.
- Multiplayer: no jumpscare. You are sent straight back to Nicky's house, and the Neighbor
  just walks on (he does not jump back to his start), so nobody else sees anything odd.

House
- The back window of the downstairs bedroom (left wing, the right one of the two seen from
  outside) is open now: only its border is left, no glass.
- The Neighbor no longer walks onto cabinets, beds or the wardrobe, and keeps away from
  furniture edges so he does not get stuck on them.
- Kitchen: the counters (fridge, sink, cupboard, stove and hood) are along the front wall
  right under the three windows, the sink under the middle one. The L counter is in the
  back corner.
- Pictures are only hung where there is solid wall behind them, never over a doorway,
  window or hole, and never right beside a door.
- More furniture in the empty rooms: the hall, the back rooms, the upstairs hall and the big
  upstairs room (bed, TV tables, commodes, sofa, armchair, lamp, boxes, a rug), with
  things on top of them.
- The trees' leaves are the same green as the grass.

Sounds (yours, in the sounds folder)
- dream.mp3: plays when you are near the Neighbor, louder the closer he is.
- inside_scary.mp3: plays while you are inside the Neighbor's house.
- tv.mp3: comes from the living-room TV while it is on.
- glass_break.mp3: a window breaking.

Throwing and breaking glass
- Squeeze the grip near a cardboard box or a small thing on the furniture (books, cups,
  cans, toy cars, balls, the remote, vases...) to pick it up. Let go of the grip while
  swinging your arm to throw it.
- Throw it hard at a window and the glass breaks. The noise brings the Neighbor over to look.
- In multiplayer, broken windows, throws and the TV are the same for everyone.

The Neighbor's TV
- Now and then he walks to the living-room TV, switches it on, then goes to the sofa and
  watches it for a while. His model has no sitting animation, so he stands by the sofa.
  If he sees you he stops watching and comes after you (the TV stays on for a bit).

==========================================================================================
NEW IN THIS VERSION
==========================================================================================

The puzzle (all with your models)
1. The car key hangs on the key hook upstairs, on the end wall of the landing between the
   two upstairs doors. The hook goes through the key's ring.
2. Take the key to the back of the Neighbor's red car: the trunk opens and the magnet gun
   is inside.
3. Behind the house there is a small opening in the back wall, lined with a window frame
   (you can't see into the wall). Climb up to it, point the magnet through it and HOLD the
   trigger: the lockpick on the crates inside the lockpick room flies out to the magnet.
   LET GO of the trigger to drop it.
4. Touch the lockpick to the copper padlock on the lockpick room's door. The padlock hangs
   on the door handle, the handle's post through its shackle. The door opens.
5. Inside, in the lost-and-found box, is your kid's room key (hello_neighbor_rr_key_lock).
6. Upstairs, touch the key to your lock hanging on the kid's room door handle: the lock
   drops and the door opens. (The ladder is gone, and the roofs are slippery, so the
   door is the way in.)

Bear traps
- Once the Neighbor is "advanced" (you have opened the trunk, the lockpick door or the
  basement, or after 4 minutes) he stops now and then and sets one of your bear traps on
  the floor. Step in one and you are stuck for 5 seconds. Up to 3 at a time.

Your Gorilla Tag model
- Your body is your gorilla_tag_ik_rig: the head follows your headset and the arms reach
  to your hands. Other players see you with it too, in your colour.
- The hands turn with your controllers (tilt, point, roll). Hold the controllers normally and
  the hands point forward (they used to point at the sky); roll them to slap the ground palm-down.
- Fingers: the top trigger closes the index finger, the bottom (grip) trigger closes the
  middle finger, and both together close the thumb too, for a fist: the thumb folds across
  the front of the curled fingers like a real fist (your model has no pinky). The right hand
  is an exact mirror of the left, so both hands look and bend the same. Holding something
  closes the hand around it. Other players see your fingers too.
- Things you pick up sit in your palm, by their middle, at the angle you grabbed them, and
  slide into your hand smoothly.

New look for the menus
- Every menu is restyled: ruled notebook paper taped to a dark striped wall, marker headings,
  typewriter text, and a red rubber-stamp PLAY GAME button. That includes the main menu,
  loading, caught screen, on-screen text, the loading panel in VR, the Y menu and the
  lobby messages in VR.
- Long instructions are folded away under "How to play".
- The fonts are in the fonts folder (Permanent Marker and Courier Prime, both free to
  include; see fonts/FONTS-LICENSE.txt).

Starting the game
- PLAY GAME puts you in VR straight away. The game loads in VR: a black, empty space with
  the loading panel floating in front of you (it follows your head).
- When it has loaded you are put in a random multiplayer lobby. To play alone, press Y and
  pick Single player.
- You spawn standing on the floor (no more starting half in the floor, at the start or
  when the Neighbor sends you home).

Y button menu (left controller)
- Press the 3 lines button (left controller) to open it. Y works too until the 3 lines button has worked once on that
  headset (some browsers keep that button for themselves). Point with your right hand and pull the trigger to pick.
- Create public lobby / Create private lobby: type your own code (4 to 6 digits) on the
  keypad. Friends join with that code.
- Join with code: type a lobby's code.
- Join random lobby: finds a public lobby with room in it. All of them full? Then you get a new
  one, and the next players come to you.
- Single player: leave the lobby and play alone.
- Skin colour: any colour (a colour square plus a hue bar, and quick picks). Only your fur
  changes; your face and belly stay the same. It is saved for next time.
- Mic ON/OFF: voice chat. Players hear you from your gorilla, louder the closer you are.
  If you allowed the microphone before, it turns on by itself; otherwise press Mic.

The house
- Plain white walls now use the house's own wallpapers (mostly the living room's blue one,
  with its striped band along the floor, in a slightly different shade per room).
- The red key room's window has a red frame (not the glass). The bookcase is no longer in
  front of it, and the lamp that floated under the open roof is gone.
- The landing outside the red key room has stacked boxes and crates by the key hook.
- The roofs are slippery: your hands can't grip them and you slide off.
- The Neighbor goes outside now and then (about one walk in six) and walks round his house
  (front, sides and back). Fixed a bug that froze him in the hall for several seconds and
  stopped most of his walks, including the ones outside.

The Neighbor is smarter and a little faster
- Speeds: patrol 1.8, searching 3.2, chasing 4.3 m/s (was 1.6 / 2.8 / 3.9). A good gorilla
  run still gets away.
- He notices you right behind him (within about 2.4 m), even when facing away, unless a wall
  is in between.
- He keeps chasing a little longer after losing sight of you, and heads to where you were
  running, not just where he last saw you.
- When he gets there and you're gone, he checks a couple of spots nearby before giving up.

Gorilla movement
- A bit more push from each arm swing, and a higher top speed (7.2 m/s, was 6.5).

Footsteps and hand taps
- Every surface has its own footsteps, all your recordings, a left and a right step each:
  wood (both houses' floors, stairs, porch, walls, fences, trees) = walk_wood_left/right.ogg;
  grass (the yards and the dirt path) = walk_grass_left/right.ogg; concrete (the street,
  sidewalks and Nicky's stone path) = walk_concrete_left/right.ogg. The grass and
  concrete steps were cut from the two recordings you sent (1st step = left, 2nd = right) and
  set to the same loudness as the wood steps.
- The Neighbor's footsteps are louder and you hear them up to about 13 m away (was 9 m and
  quiet). They're panned hard left/right, a little duller when he's behind you, and muffled
  through walls, so you can tell where he is. Change NEIGHBOR_STEPS in index.html to tune it.
- Your hands make a sound when they hit something, using the same recordings (a little
  quieter): grass, concrete or wood. Other players in your lobby hear your taps too.

The Neighbor has a life of his own (and a memory)
- He only cares about his own property. Walking on the street, the sidewalk or the front lawn
  outside his fence, he leaves you alone, even if he sees you. Step through the gate, climb the
  fence or come into his house and he goes after you. Once he's chasing you he follows you to the
  street, like before, and gives up when you cross it.
- He gets mad. Every time he catches you trespassing he gets angrier: a little faster, he hears
  noises from further away, searches longer and doesn't give up as quickly. The menu text at the
  bottom shows when he is angry or furious. He calms down slowly (a few minutes) if you leave him alone.
- He gets to know you. He remembers:
  - how you got in (the gate, the spot you climbed the fence, the door or window you came through).
    He goes and waits there, and sets his bear traps on your way in once he is angry;
  - where he has seen and heard you (your routes). He patrols those places more often, and the more
    he knows the less he wanders;
  - the closets you hid in. He comes and checks them, and if you're in there he pulls you out.
  When he loses you, he searches the places he knows you go first.
- He forgets everything when the game restarts: Y menu > "Restart game" in single player, or when
  you leave a lobby.
- Leaving a lobby (Y menu > "Single player") puts you back where you spawned and restarts the whole
  game: items, doors, the puzzle, traps, and the Neighbor's memory. Switching to another lobby gives
  you a Neighbor who doesn't know you yet.

The Neighbor jumps through windows
- He uses the jump animation from your Neighbor model (JumpStart, JumpLoop, JumpEnd). When a
  downstairs window is between him and where he's going, and going round through a door is a lot
  longer, he runs at the window, jumps through it and smashes the glass (with your glass sound and
  shards). Broken windows and the open window he just jumps through.
- While chasing or searching for you he always takes the shortcut. On patrol he only does it
  sometimes. Upstairs windows are too high; he doesn't jump out of those.
- Smashed windows stay broken until the game restarts (single player) like before.
- The window glass now has a light white tint: you can notice it, and still see through it.

The Neighbor sleeps in front of the TV (your new animations)
- Your animation model's animations are now on our Neighbor too (models/hello_neighbor_extra_anims.glb).
  He keeps all his old animations; the new ones are added. Used now: sleeping in a chair, waking
  up, spotted (the notice), surprised. The rest (phone, bottle, key, piss, generator, look around,
  ...) are loaded and ready for later.
- When he watches TV he always falls asleep. Mostly on the sofa, sometimes in the big armchair.
  He sits on the cushion with his feet on the floor, turned a little toward the TV.
- Glass breaking, any noise he hears, or someone walking right up to him wakes him. Getting up
  takes him about 4 seconds; then he looks around and goes after the noise, or after you if he
  can see you.
- When he spots you he first plays the notice animation (about a second), then chases you.
- His chest and neck no longer stretch in the new animations (the neck now bends between his
  chest and head like it should).

The Neighbor jumps over fences
- Same as the windows: when the way round through the gate is much longer, he runs at the fence,
  jumps over it and lands on the other side. He doesn't jump onto your side of the street.

Getting caught / joining a lobby
- When he catches you, you're sent back to spawn right away (before, it could take a while if a
  hand was touching something).
- Joining or creating a lobby puts you at spawn. A new or empty lobby also resets the game; joining
  a match already going doesn't reset anything, it only puts you at spawn.

Living room and hall (the way you marked them)
- The sofa is on the back wall, right of the door, a little off the wall.
- The cupboard (hiding spot) is on the TV wall, with the boxes to its right.
- The TV stand is in the corner by the front wall, turned to face the sofa.
- A big armchair is near the rug, turned to the TV, with boxes in the corner behind it.
- The cupboard that stood out in the yard is gone from there; it's now in the downstairs hall
  outside the bedroom (still a hiding spot).
- Removed: the TV table in the back-left room, the sheet-covered chair, and the sofa and armchair
  in the back-middle room.
- Your two new picture frames (oval and rectangle) hang around the house with the old picture.
  They are "picture_oval / picture_rectangle (Hello Neighbor)" by sliverhn on Sketchfab, CC BY 4.0
  (the licence asks for this credit).

Bathroom door
- The bathroom doorway downstairs (the tiled room at the back right) now has a door. It has no
  key and opens like any normal door.

Cosmetics (Y menu > Cosmetics)
- Tabs for Hats, Face, Neck, Pins and Hands. Tap an item to wear it, tap it again to take it off.
  One item per tab. What you wear is saved and other players see it on your gorilla (your own hat
  and glasses aren't drawn for you, so they don't block your view).
- Everyone: all the main-city cosmetics.
- Early access (over): the yellow sun hat and the Early Access badge. Players who had them keep them, and get the badge
  without claiming it. Nobody new gets them (EARLY_ACCESS = false in index.html).
- Owner and moderators only: the admin badge and the admin stick. They only show in the menu for
  the IDs listed in ROLES, and other players' games won't show them on anyone else.
  Owner: M9TE (HN-ASTZ-6R6N). Moderator: nate (HN-DRC9-U9ZX). To add more, put their ID in ROLES
  in index.html with 'owner' or 'mod'.
- Removed: the trucker hat that says GORILLA TAG.
- The Cosmetics page shows a picture of every item. On the left, a gorilla in your colour, standing
  with its arms down and out at its sides and turning slowly, wears whatever you pick, so you can see it
  before you play.
- Players in room (menu): everyone in your lobby. Mute someone (you stop hearing them, it's remembered)
  or Add friend. They accept from Friends, or it's instant if you both add each other.
- Friends (menu): shows where each friend is (lobby, private lobby, alone, offline). Join takes you
  to them, even into a private lobby without the code. Only friends can see where you are.
- Chest: the Ties tab (bow tie) and the Pins tab share one spot, so you wear one or the other.
  Putting on a tie takes off your pin, and the other way round.
- Staff names are locked to their player IDs: nobody else can be "M9TE" or "nate", whatever the
  capitals, spaces, _ or numbers-for-letters (M9te, m_9_t_e, NATE, N4te, Nat3, nate1 ... are all
  blocked). Anyone who already had one of those names is asked to pick a new one, and other players
  see a copied staff name as "Player" plus the last 4 of their ID.
- Removed: the goggles, both scarves, the ushanka, the beanie and the cloche (50 cosmetics now).
- No fur pokes through: every hat, face and neck item was tested against every bit of the
  gorilla's skin and fitted so the skin stays inside it. (The witch hat's brim is solid, so it
  rests on top of the head.)
- How they fit (worked out from the gorilla model):
  - Hats go ON the head: the head sits inside the hat, the hat comes down to the forehead (just
    above the brow) and is centred on the skull, and the top of the head never pokes through. The
    ear horns may stick out at the sides, like a real gorilla's.
  - The pineapple, banana and fez rest right on top of the head, over the middle of the forehead
    (no gap, nothing floating); the cat-ear headband hugs the top of the head.
  - The party hat sits on top, with its elastic down the sides of the face and under the chin.
  - The flower crown, sweatband and forehead mirror go all the way around the head like a crown,
    with the ears inside, sized so the head just fits.
  - The headphones' cups sit on the ears; the earrings hang from the ears.
  - Glasses sit on the eyes (each pair is sized so the lenses line up with the
    eyes); eyepatches cover the eye itself, and the double eyepatch's strap runs level round the head.
  - The big eyebrows sit right on the brow; the surgical mask covers the mouth and nose.
  - The golden head covers the whole face, with the eyes showing through its slit.
  - Pins and badges are small and sit on the upper chest, just right of the middle (as you look
    at the gorilla), sunk into the fur so they don't stick out.
  - The stick and the flag are held in your fist and turn with your hand; balloons float above
    your fist on a string.
- Credits (CC BY 4.0, from Sketchfab):
  "Gorilla Tag Main City Cosmetics" by KPMisParrot
  https://sketchfab.com/3d-models/gorilla-tag-main-city-cosmetics-6e8299422d774787810aaf71422a12de
  "Gorilla Tag Admin Badge and Stick" by vrmanABCDE
  https://sketchfab.com/3d-models/gorilla-tag-admin-badge-and-stick-8d7fd49024e446c2b535985d4826d46e
  "Hello Neighbor Car" by v4868684 (the car that speeds down the road)
  https://sketchfab.com/3d-models/hello-neighbor-car-550212f90e464ad6a7cf6c5ad2d29ac8
  "Peanut Butter" by KKarlie (the peanut butter jar; its lid has fewer points here)
  https://sketchfab.com/3d-models/peanut-butter-c76c5972b4ff4517ab03539cfadef99c
  "Hello Neighbor Flash Light" by Juandaneitor master (the flashlight in a blackout)
  https://sketchfab.com/3d-models/hello-neighbor-flash-light-47bc650c98d34fe7bea5ca8aba63166f
- Sounds of the flooded basement: the water, the valve, the fish's motor and its jaws are real recordings from
  Meta's Oculus Audio Pack (CC BY 4.0), cut and looped; the splash is a free recording (CC0).

Your username and player ID
- Before you can play you have to create a username (3 to 16 letters, numbers, spaces or _).
  PLAY GAME stays locked until you do. Names that could pass for staff (owner, mod, admin, ...)
  aren't allowed.
- You get a player ID (like HN-7KQ2-M9XD), made once and kept on that device for good.
- Change your name with "Change name" on the start screen; after a change you have to wait 3 days.
- Y menu: "Show my ID" (bottom left) shows your name and ID; it's hidden until you press it.
- Multiplayer here is peer-to-peer (no game server), so a name can't be checked against every
  player in the world, and the ID lives in that browser (clearing the browser's data makes a new
  one). In a lobby, if someone has the same name as you or as someone who joined before them, their
  tag shows part of their ID (like "Sam #M9XD"), so nobody can pass as someone else.
- Owner and moderator badges: send me the two IDs and they get a badge on their name tag.

Lobbies reset properly
- Making a game (public or private) resets everything: doors shut, windows whole, bear traps gone,
  things back in place, puzzle locked, the Neighbor starting over.
- Joining a lobby nobody is in resets it too. When everyone else leaves, the game resets.

Multiplayer sync fixes
- You now see what other players are holding (it follows their hand), and things they're holding
  drop if they leave.
- Bear traps show up for everyone (before, a trap was sent with the same message name as a hand
  tap, so the other players' games took it for a tap sound).

Talking
- A player's gorilla opens and closes its mouth with their voice (my own simple mouth on your
  gorilla model).

Neighbor clones (mod menu)
- "Spawn Neighbor" clones him right where he is. A clone doesn't know where you are: he patrols, looks,
  listens, chases, searches and can catch you, like the real one. Each has his own route, they go
  around each other, and in a chase the others come from the sides.

Loading fix 2 (December)
- All pictures were unpacked at the same moment (over 130 at once, more than a gigabyte), which can be
  too much for the headset. Now 4 at a time, and each unpacked copy is thrown away once it is on the
  graphics chip. Nothing was removed or made smaller. A download that hangs is tried again, and if the
  headset drops the graphics the page starts again by itself.

Bugs fixed (December)
- Joining a lobby: everyone now has the same game. About half the time a newcomer was never told what
  had happened (broken windows, unlocked doors, moved things) and started from an untouched house.
  Your own broken windows and moved things don't come along any more either.
- Picking single player while "Join random lobby" is searching stops the search.
- Changing your mind while a lobby is connecting no longer puts you in the wrong one.
- The Mic button turns the microphone on if it was never allowed (it said ON without a microphone).
- Leaving VR while in a closet or a trap no longer leaves you stuck when you come back.
- When the lobby's host leaves while the Neighbor sleeps, he doesn't break.
- One error in the game can't freeze everything any more.

Loading fix (missing textures)
- When a model's picture failed to decode (it happens on the Quest when many are decoding at once),
  the model loader just left that part without a texture and never tried again. Now each failed
  picture is tried again (full size, nothing lowered), a model that fails to download is
  downloaded again, and the grass texture retries too.

Upstairs and the back rooms
- Lots more boxes, crates and small things upstairs: along the walls, out in the middle of the
  rooms, in the hall at the top of the stairs and around the rug in the big room.
- Removed: the black swivel chair by the lockpick room and the big red ball on the corner box.

Quest loading fix
- Since PLAY GAME started going straight into VR, the house was loaded after VR had started.
  One loading step (the soft light and reflections on every model) is drawn off-screen, and
  inside VR it was drawn through the headset's eye cameras, so models came out dark and flat
  and textures looked missing. It is now built when the page opens, before VR starts.
- Nicky Roth and the vase use an older material format this three.js no longer reads, so their
  textures never showed. The game now reads that format (your model files are unchanged).

Hands point straight
- The hands are lined up from their own bones: with the controllers held normally and pointed
  ahead, both hands point straight forward and level (before, each was turned about 10 degrees
  outward and tipped down).

Single player: getting caught resets everything
- The items go back where they started (including anything you were holding), the puzzle
  re-locks, and every door goes back to how it was at the start, closed doors closed.
- Door frames are the same colour as the doors.
- Broken windows lose their inner frame, so you can climb out.
- Windows and doors on the second floor.
- Furniture is pushed back off any wall it would poke through.
- The Neighbor closes doors behind him.
- Drawers hold only small things.
- The lockpick room and the hole room have your bookcase, missing posters, shovel, broom and
  bowling ball (the shovel, broom and ball can be thrown).
- Basement padlock: no key next to it any more, and it hangs on the handle.

Sounds
- Your door sounds: door_open_user.mp3, door_close_user.mp3 and door_locked_user.mp3. A
  locked door plays the locked sound and stays shut.
- Inside the Neighbor's house you no longer hear the outside.
- Small sound effects (doors, drawers, pickups...) only carry a short way: you have to be
  close to hear them.

The street
- The block is flat; the hills start behind it.
- A loop of roads around the whole block: a back road behind each row of houses and cross
  streets at both ends, with sidewalks.
- More of your houses face the back roads.
- Your power poles and light poles line the new roads, with missing posters on some poles.
- Your cars are parked at the curbs, and there are fences behind the backyards.
- Boxes, crates and the lost-and-found box sit by the curbs.
- Your trees line both sides of every road.

Not done (as I said before)
- The house and rooms keep my own arrangement; they are not rebuilt to copy the original
  game's screenshots. Things you point at specifically (the key hook upstairs, the bookcase,
  the boxes) are moved where you ask.


MOD MENU, REPORTS AND BANS (owner and moderators)
- Staff key: M9TE and nate each paste their secret key once on the game page (box under the username).
  The keys are in dist/STAFF_KEYS_PRIVATE.txt, which is NOT in the zip: never upload or share it.
  Without the key nobody sees your staff badge and you can't ban. Copying a staff player ID does nothing
  without the key.
- Mod menu: press B on the right controller. It opens in front of
  you like the Y menu: point and pull the trigger.
  Fun: fly (hold A), long arms, platforms (grip), speed boost, low gravity, rainbow fur, teleport gun
  (trigger), invisible me, spawn Neighbors (clones, see below) and Fredbears (they always know where you are), bring everyone,
  launch everyone, freeze everyone, confetti.
  Disasters (everyone in the lobby): Neighbor flies at you, super fast, slow-mo, bugged out, giant, tiny,
  invisible, comes to me, Neighbor swarm, Fredbear hunts, moon gravity, ice hands, bouncy world,
  blackout, CHAOS, stop all.
  Safety: reports, banned players, everyone in the room with History (their saved reports) and Ban.
- Bell (top left of the Y menu): update notes for everyone; staff also see private staff notes and player
  reports. The red circle goes away once viewed and stays away. Add notes in UPDATES in index.html.
- Players in room (Y menu): tap a player to Mute, Add friend, Report (and Ban for staff).
- Reports: they reach M9TE/nate's bell (Y menu > bell > Player reports) as soon as one of them is online.
  A player reported by REPORT_BAN_AT different players (10; change the number in index.html) is banned
  from multiplayer automatically. Staff are never auto-banned. One person reporting twice counts once.
- Bans: a banned player can only play single player. Unban from Banned players; it reaches them the next
  time they are online. Note: there is no server, so someone who clears their browser data gets a new
  player ID and is no longer banned.
- Servers page: every lobby that is open right now, private ones too, with a Join button. Single player
  isn't listed. Players are told in the bell that staff can visit private lobbies. Private codes are only
  sent to someone whose staff key checks out.
- Me page: show or hide your OWNER/MOD icon (other staff still see it), or use another name for now. Your
  real username comes back when you close the game or press "Use my real username".


DECEMBER UPDATE
- The house you start in has doors, windows and furniture. The upstairs door is locked for good.
- Every 1 to 2 minutes a car speeds down the road. It honks; if it hits you, you go flying and drop what
  you carry.
- Name tags use a pixel font (Press Start 2P, licence in fonts/FONTS-LICENSE.txt) with no banner.
- The chase music comes from where the Neighbor is.
- New sky with soft clouds that blends into the fog.
- Caught while stuck in a bear trap: you go home now.
- The stick sits in your fist. Anything you wear in your hand hides while that hand carries something.
- Runs lighter: things you can't see from where you are aren't drawn. No models or textures were removed.


THE NEW LOOK, THE BASEMENT AND KEYS

Outside
- The Neighbor's house, yard and street are set up like the Hello Neighbor picture: the trail, the broken
  fence with his car up on it, tall fences round the sides and back (small ones in front), the slim sidewalk, the light and the shadows.
- His house and the street are 12 m closer together than before. Everything on your side moved along.
- The car's trunk really swings open when you unlock it with the car key.
- Big hills all round with rows of houses and woods. Far-away ones are pictures of your own models; they turn
  into the real models when you get near, so the headset has little to draw.
- Everything has a shadow: trees, houses, fences, cars, the Neighbor, players and loose things.
- Sun shadows are drawn once, not every frame. Settings (Y menu) can turn them off.
- Left out: the ladder by the porch (it was taken out earlier).

Inside
- Dimmer than outside: the hanging lamps are on, and sunlight falls in through the windows.

Basement
- The basement door in the house still needs its key. At the bottom of the stairs you go down into the
  basement. The first doorway has only a frame. The second has a locked door: touch it and you're back at the
  start with +500 Keys (once per map reset). You can also walk back up.

Keys and the shop
- Keys are the game's own money (never real money). Your total is at the top of the Y menu.
- Cosmetics cost Keys, and everyone starts with none. Try on, then Buy. Staff own everything.

Multiplayer
- The map resets every 20 minutes and everyone goes back to the start.
- The Neighbor gets 5% faster for every extra player.
- Fredbear is off in public lobbies unless a moderator is there and spawns him. Making a private lobby has a
  Fredbear on/off choice.
- Names have a swear filter and a length limit. Doors can't be spammed.
- Settings page: volumes, shadows, name tags and more.

Mod menu, new
- Spawn car, Become Neighbor, give Keys (to yourself or a player), Close server, live server list.

EARLY ACCESS V1

The street
- To the left (facing the Neighbor's house) the road bends and climbs a hill in purple haze. To the right it runs
  straight and flat to a city. Trees, white fences and tall grass along it, bare earth by the curbs, no road lines.
- Invisible walls all round the neighbourhood: nobody can leave the map, and thrown things bounce back.
- Several cars can come at once, faster, and they swerve a little.

Playing
- Hiding in shelves and lockers has a cooldown. Roofs are more slippery.
- Throw something at a bear trap to set it off. A trap going off tells the Neighbor where it was.
- The Neighbor guesses where you're heading, and gives up when he can't reach you (on a roof). Fredbear is a bit faster.
- A player's face changes when they talk.
- Items stay in the world when the player holding them leaves.

Shop and cosmetics
- The shop hangs on the wall in your house, with your Keys on top.
- A tie and a badge can be worn together. Six outfits can be saved (Y menu > Cosmetics > Outfits).

Y menu and settings
- A clock with your own time. Settings > More: snap or smooth turning (right stick), hide my title, and
  blood + ragdolls (experimental, off by default).

Lobbies
- Public lobbies hold 8 players, private ones 12. The map no longer resets when everyone else leaves.
- When making a private lobby: Fredbear, Peaceful (off unless you turn it on: doors open, no Neighbor, no reward
  in the basement) and Map resets on/off.
- The server browser shows how many reports a server has and lists single players (you can't join those).

Mod menu, new
- Undetectable, Show player IDs, titles, take Keys, reset a username, timed or permanent bans, and a Room tab to
  pause, rewind or run the map reset. A banned player can only play single player and sees the reason and time left.

Faster
- Trees, grass and fences behind you aren't drawn in VR. No models or textures were removed.


Credits (CC BY 4.0, from Sketchfab)
- "city-hello-neighbor" by Youthful strawbewwy
  https://sketchfab.com/3d-models/city-hello-neighbor-fcfe613a64f74b65a6c59f8bb7671b85
- "Basement (Hello Neighbor Alpha 2)" by Tom_cat
  https://sketchfab.com/3d-models/basement-hello-neighbor-alpha-2-86d8a381636e420f9ca38134b5bd00b3
- "Hello Neighbor Tree" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-tree-7606e2825e5a424ebdfa1982c292db2a
- "SM_ Fence Tall_ Whole" by kulanova56
  https://sketchfab.com/3d-models/sm--fence-tall--whole-0ee4a1176d5749879dae1a05262796a9

THE NEIGHBOURHOOD (update)
- The road to the left climbs and bends right after the houses next door. The back roads and cross streets behind both
  houses are gone. The invisible walls stand closer: just before the hill, by the last house on the right, and at the
  fences behind the two houses (EDGE in index.html).
- Houses far away use models/houses_far.glb: your three houses with tiny 128 px textures and without the smallest parts.
  Within 55 m the full model is there instead (TOWN.full). You also see further than before.
- The parked cars are the model of the car that speeds past, with the bodywork painted blue, green and purple (parkCar).
  The red car and the yellow car are only at the Neighbor's and the player's house.

FASTER (update)
  - models_fast/ holds the same models as models/ with their pictures in the headset's own format: same size, about a quarter
    of the memory. basis/ is the small unpacker for them (Basis Universal, Apache 2.0). Keep both folders with the game.
  - The nearest things are drawn first. Nothing is hidden or shortened for speed.
  - In VR only the headset's own frames are drawn (before, a second loop with an old head position made the view judder).
  - Y menu > Settings > the FPS box shows: pictures per second / what the headset wants, then work per picture.

THE CAMERA (update)
  - Y menu > Camera. Record, photo (with a timer), four views (my eyes, behind me, selfie, put it down), smoothness, wide view,
    distance, height, 24/30/60 Hz, 720p/1080p, wide/tall/square, filters, what you hear in it. X on the left controller while the
    camera is on: press = photo, hold = film. Up to 10 minutes per video.
  - Photos are JPG, videos MP4 (H.264 with sound), made on the headset. They're kept in the game's storage and sent to the
    headset's Downloads. The web page also lists them.
  - lib/mp4-muxer.mjs writes the MP4 files (mp4-muxer 5.2.2 by Vanilagy, MIT, see lib/mp4-muxer-LICENSE.txt). Keep the folder with the game.
SOUNDS (update)
  - Only recordings are left, plus the footsteps' stand-in and the car's hit. No sound for: picking up, dropping, menu buttons,
    unlocking, drawers, hiding, traps, being spotted, the car's engine and horn. To give one a sound, add its file to SOUND_FILES.
TESTERS (update)
  - Players with the Tester title own the early access items (badge and yellow sun hat) and wear the badge the first time.
NAMES (update)
  - Everybody makes their own name once, on a keyboard in VR, before they join a lobby (players who had one: it's typed in already).
    Not allowed: "gorilla" + numbers, rude names, staff names. After that, every start shows "Press the 3 lines button" for 15 s.

UPDATES (new)
  - The game looks for a newer version by itself when it opens, and loads it before you start.
  - If an update comes out while you play, you get one message, and the menu has a green "Update now" button. You choose when.
  - Nobody has to install the app again for an update.
  - For whoever puts a new version on the website: upload index.html first, and version.json 11 minutes later (GitHub can hand out
    old copies for 10 minutes). The build number in both must be the same.
  - Settings shows your version and if it's the newest.

THE BIG UPDATE, December 26 (newest: where it says something else above, this is right)
  - Basement: behind the second door there is a maze, a new one every game and the same one for everybody in a lobby. The
    locked door that gives you your Keys is at its end. Be the Neighbor has no maze.
  - The window of the room with the basement key is boarded up until that room's door is unlocked. The key can't be taken
    before that either.
  - Throwing something at the Neighbor stuns him (once a minute). He can repair windows (one every 30 s), and pick things up
    and throw them at you (every 20 s): that slows you down for a moment.
  - Be the Neighbor: no camping, you have to be close to catch someone, X = bear trap (every 45 s), grip = pick up and throw,
    trigger at a broken window = repair it. Keys go back to their place when the one who had them is caught. When the
    basement opens everybody has 1 minute to get inside, then the Keys are given. Caught in that minute = you watch.
    Private games work too, but give no Keys and don't count for the leaderboard.
  - Leaderboard in your house and in the menu: wins, Keys, kills. There is no server: every game remembers who it has met and
    passes that on, so it fills up as people play, and someone who changes the game's files could cheat on it. Owners and
    moderators are not on it, and can take someone off (menu > Leaderboard > X, twice).
  - Colours: red, green and blue from 0 to 9 each. Everybody's old colour is gone.
  - Shop: higher prices, sorted, with a Mine page. The Early Access badge is free for everybody.
  - Menu: three groups (play, people, you). Friends page: appear offline to your friends. New FPS
    counter.
  - Mod menu: a Party page. Titles: Owner in rainbow, Co-Owner in gold.
  - Players are a bit smaller (RIG.scale 0.84, STAND_EYE 0.64); everything they wear is fitted to that by itself.
  - Blood and ragdolls (Settings, off at first): bodies roll and slide, blood lands on walls and floors and dries.
  - Speed: the Neighbor finds his way about 20 times faster (that was the biggest hiccup), his animations skip what never
    moves, nothing outside is drawn while you are in the basement, and players send less than half as much.
  - Multiplayer: two players whose internet can't reach each other now see and hear each other through a third player in
    the server (meshTransport in index.html). Exactly 8 fit in a public server; whoever is too many gets another or a new
    server. Two groups in one server that never found each other come together by themselves.
  - Voice repairs itself: a voice that didn't arrive is asked for again, a microphone that stopped is opened again, and
    sound starts again after the headset was off. Two players alone whose internet can't reach each other still can't
    play together (that would need a paid relay server).
  - FPS counter: only the numbers, no background.

UPDATE 1.2.1, December 27
  - Basement: knee-deep water (WET in index.html) and a fish that catches whoever it touches. Turning the valve in the maze
    lets the water out, stops the fish and unlocks the exit. Before that the door says "Door is trapped by the water!".
  - Be the Neighbor: 3 lives each round, then you watch; they don't count once the basement is open. Stunned 3 times: he
    loses one ability for that round and is slower. Your house shows your chance to be the Neighbor.
  - Keys and the magnet go back 6 seconds after they were dropped. The magnet can't fall through the window and only picks
    up the lockpick there.
  - Cars kill you. Ragdolls are on at first and have their own setting, apart from blood.
  - Player of the Day next to the shop (a player at most once a week), titles for the top 3, players online above the door,
    the Discord link.
  - Reports need at least 10 letters. 100 Keys for the reporter when the player gets punished.
  - Mod menu: ghost mode, own player limit for private servers, stop the round, choose the next Neighbor.
  - Camera: films in the background (a worker), costs nothing while nobody looks through it. Render scale from 30%.
  - Cosmetics: every one was fitted again (COS_PUT); the models are the same. New: peanut butter.
  - Update message: comes back on the screen every minute until you have the update.

PATCH 1.2.2, December 28 (newest: where it says something else above, this is right)
  - Leaving: headset off, battery dead or game closed for 12 seconds = out of the server (AWAY in index.html). Back within
    2 minutes = the same server again. 2 minutes without moving = your own world, with a warning 20 seconds before.
  - Anti-cheat (FLY in index.html): whoever stays more than 28 m up without standing on anything (the Neighbor's roof is
    at 20 m) and isn't staff is banned for 14 days, "You were banned due to cheating". The other players' games notice it
    too, take the cheater out and report it. Staff can take a ban back: Reports, Unban. It can't stop somebody who changes
    the whole game on their own headset from playing alone, but the others don't let them in any more.
  - Banned for cheating: the whole game is dark red and broken for as long as the ban lasts (CHEAT in index.html). Bursts of
    shaking and tearing, every sound at once (quietly), somebody runs at you. Nothing flashes quickly.
  - Blackout (mod menu): really dark, no name tags, everybody has a flashlight. The trigger of that hand turns it on.
  - Basement: the maze is 14 x 14 with halls, 6 valves (WET.N) and maps on the walls. The water stands up to just under your
    chin and slows you down. Every valve lets a sixth of it out; with all six open the fish stops and the exit unlocks.
  - Our Discord: a 3D logo on the lawn in front of your house. Point at it and press the trigger: it opens in the browser.
    The outline of the logo is from simple-icons (CC0).
  - Fredbear has no footstep sounds.

FUN+, December 28 (mod menu, staff only)
  - The page Fun+ (fpMenu in index.html): Desert Eagle, Giant dancer, Dance crew, Next dance, Blow up the house, Meteor shower,
    Giant toys, Tornado, The floor is lava, Count down from 10 / 30, Fun+ off. Everybody in the same server sees it, also who
    comes in later; it stops when the staff member leaves. Nothing of it kills you or costs a life.
  - The dances (FPD) are made for this game: 12 of them, backflips too. The giant (FP_BIG) stands behind the house, about 140 m tall.
  - Shot at: a player bursts into fire and smoke and is back in their house; the Neighbor is gone for 8 seconds; his house
    explodes (houseBoom), a pile of dirt lies there for 15 seconds, then it comes back in a cloud of dust, exactly as it was.
  - The gun is "Desert Eagle Gun" by attix84work, CC BY 4.0 (made smaller for the headset):
    https://sketchfab.com/3d-models/desert-eagle-gun-1605b6c38826433fb3fe564e1d043199
  - Meteors (METEOR in index.html): the rock, its glowing cracks and the flames are painted for this game (meteor_rock.jpg,
    meteor_normal.jpg, meteor_map.png). All fire and smoke together is one thing to draw.

UPDATE 1.3, December 28 (newest: where it says something else above, this is right)
  - Hide and Seek (NEW): a switch when you make a private server (HSM, HS_TIME and the hs... functions in index.html). The Neighbor
    (a player, somebody else every round) sleeps on the couch for 1 minute, then has 3 minutes to find everybody; 30 seconds
    break. The property is closed: a tall fence and invisible walls up to 60 m. Every door is unlocked except the basement; no keys.
    Caught = out until the next round. Stunning him lasts longer (6.5 seconds).
  - Night (NIGHT, nightStep and ntSky in index.html) during those rounds: a sky with stars and a moon, moonlight with its shadows,
    street lamps, lights in some of the other houses' windows. The break is by day.
  - Ragdolls are always on, stay for 1 minute and just vanish. 3 seconds in grey where your head was when you die.
  - Experimental gore (Settings, off at first): chunks, limbs that come off, more blood.
  - Normal game: the Neighbor sometimes sneaks up without the chase music, closes doors behind him, and a car (or the gun) knocks
    him over for 5 seconds. Once the basement is open and drained, at most 2 minutes are left.
  - Be the Neighbor: he can carry ragdolls; better camping detection; the light fades to red once the basement is open.
  - Player of the Day: one of three poses by chance (POD_POSES, POD_USE), with the colour and clothes of this moment.
  - Friends: favourites, a filter, and who sees you online (everybody, only favourites, nobody). Outfits save your colour.
  - Mod menu: Neighbor Traffic, car crash into the house, T-pose only, big gorilla, better ragdoll rain, announcements for your own
    server and announcement types, reset a name, more labels in the server list.
  - Desert Eagle: people fall over as a ragdoll; recoil, slide, shells, bullet holes, windows break. The shot is a real recording of
    a .45 pistol from the Free Firearm Sound Library (CC0).
  - Anti-cheat: a changed game can't play online (its code is compared with the published one), players check each other, impossible
    speed, arms, scores and far-away actions are caught, bans of 7 or 14 days, also for the same internet connection (everybody
    in one home shares that one!). There is no server, so somebody who rewrites the whole game can still play alone.
  - Longer list of names that aren't allowed. The Discord logo asks first. Loading screen, render scale at once, dirty toilet,
    closets only open from the front.

UPDATE 1.3.1, December 30 (newest: where it says something else above, this is right)
  - Speedrun (SR in index.html): alone, 3 seconds to get ready, a timer until you are out of the basement. The seed decides the
    keys and the maze. Confirmed and unconfirmed runs; the owner and co-owners move them.
  - Bans go for the headset (PASS): the app tells the game which headset it is, as a signed fingerprint, never the number itself.
    Multiplayer is only in the app. There is no server, so nothing is ever 100 percent safe, but a new account, another internet
    connection or deleted cookies don't help any more.
  - The Neighbor doesn't stalk any more. Cars: 1 in 10 is a lot of traffic, 1 in 100 Neighbor Traffic, 1 in 1000 a crash into the house.
  - Basement: clear water that stays inside, darker, with shading. Better gore and blood. No arm stuck on the edge of a roof.
  - Moderators have limits (MOD_NO); the owner and co-owners have a Database page and can make moderators.
  - Fun+ (fun mods, FP_KEYS): Ten-Thousand Milks, Concert, Nicky Happy, Rampager, Conga line, Neighbor tower, Tiny Neighbors, Violent
    Neighbor, Farting Neighbor, Big head. Weapons (WEP): shovel, bowling cannon, milk launcher, fart blaster, meteor broom.
    models_fast/nb_crowd.bin: the Neighbor with fewer triangles, for crowds.
  - Things with the same shape and look are drawn together (TWIN). They look exactly the same as before.
  - Sounds, all CC0: party_band.ogg is put together for this game from real instruments (VSCO 2 Community Edition: tuba, trombone,
    horn; drum, claps and tambourine from a CC0 sound pack); crowd.ogg from OpenGameArt; fart1-3.ogg are real burps from Freesound
    (FSD50K), slowed down; slam.ogg and milk_splat.ogg from CC0 recordings.


Update 1.4: Act 3 (Jan 1)
=========================
- Act 3: the whole house, puzzles, keys, fear zones, train and basement, alone or in multiplayer. Menu, Game modes, Act 3.
- New red CONTENT CREATOR tag with the Finger Painter badge.
- Credits for Act 3 and the badge:
"Hello Neighbor: Shadow Man / The Thing (Rigged)" by ultbee (CC BY 4.0, moved and given loose flying pieces)
  https://sketchfab.com/3d-models/hello-neighbor-shadow-man-the-thing-rigged-61c538307d3140d5a03438ae61f44696
"The Gorilla Tag Finger Painter Badge" by KPMisParrot (CC BY 4.0)
  https://sketchfab.com/3d-models/the-gorilla-tag-finger-painter-badge-1c713c8f49054756920dff532776e29e
- Credits (CC BY 4.0, from Sketchfab):
  "Gorilla Tag Main City Cosmetics" by KPMisParrot
  https://sketchfab.com/3d-models/gorilla-tag-main-city-cosmetics-6e8299422d774787810aaf71422a12de
  "Gorilla Tag Admin Badge and Stick" by vrmanABCDE
  https://sketchfab.com/3d-models/gorilla-tag-admin-badge-and-stick-8d7fd49024e446c2b535985d4826d46e
  "Hello Neighbor Car" by v4868684 (the car that speeds down the road)
  https://sketchfab.com/3d-models/hello-neighbor-car-550212f90e464ad6a7cf6c5ad2d29ac8
  "Peanut Butter" by KKarlie (the peanut butter jar; its lid has fewer points here)
  https://sketchfab.com/3d-models/peanut-butter-c76c5972b4ff4517ab03539cfadef99c
  "Hello Neighbor Flash Light" by Juandaneitor master (the flashlight in a blackout)
  https://sketchfab.com/3d-models/hello-neighbor-flash-light-47bc650c98d34fe7bea5ca8aba63166f
- Sounds of the flooded basement: the water, the valve, the fish's motor and its jaws are real recordings from
  Meta's Oculus Audio Pack (CC BY 4.0), cut and looped; the splash is a free recording (CC0).


Model credits (from Sketchfab; CC BY 4.0 unless it says something else)
- "Gorilla Tag Ik Rig" by wiz
  https://sketchfab.com/3d-models/gorilla-tag-ik-rig-aa8410e08a8a4686a93ff765e112656e
- "Hello Neighbor Alpha 2-3 Door(with skeleton)" by ProBilly
  https://sketchfab.com/3d-models/hello-neighbor-alpha-2-3-doorwith-skeleton-2e74f4a6234d4107a24b58eb09e6535e
- "Hello Neighbor Car" by SurpriseSandwich
  https://sketchfab.com/3d-models/hello-neighbor-car-7e652f00d10e48a89478d2ffe23ef881
- "Hello Neighbor 2 Crowbar Remastered" by Viktor™
  https://sketchfab.com/3d-models/hello-neighbor-2-crowbar-remastered-523a7ff785a84f6d971cae6a80be8709
- "SM_ Fence Tall_ Whole" by kulanova56
  https://sketchfab.com/3d-models/sm--fence-tall--whole-0ee4a1176d5749879dae1a05262796a9
- "Hello Neighbor - Key Card" by Youthful strawbewwy
  https://sketchfab.com/3d-models/hello-neighbor-key-card-e8f2086125cc4b0cb68b814b126cae2f
- "Hello Neighbor Old Door Remake (Finished)" by Tastergames12
  https://sketchfab.com/3d-models/hello-neighbor-old-door-remake-finished-11a00d8e1d6749d0a4fe0e30af798148
- "Hello Neighbor PC" by morsita
  https://sketchfab.com/3d-models/hello-neighbor-pc-613cecc7c70547a7af2ee1df6ade27aa
- "Hello Neighbor Houses" by AdamNeverStopsGaming
  https://sketchfab.com/3d-models/hello-neighbor-houses-2829dfa342294138b8eccc01a08b75d3
- "city-hello-neighbor" by Youthful strawbewwy
  https://sketchfab.com/3d-models/city-hello-neighbor-fcfe613a64f74b65a6c59f8bb7671b85
- "Copper Lock" by Giygas3.0
  https://sketchfab.com/3d-models/copper-lock-af56c202754c4037b2105f5a7e9aaf69
- "Desert Eagle Gun" by attix84work
  https://sketchfab.com/3d-models/desert-eagle-gun-1605b6c38826433fb3fe564e1d043199
- "Fence" by GeorgeZemtsov
  https://sketchfab.com/3d-models/fence-5a1f27da2e0d454490ed1375c34e92ad
- "Hello Neighbor 2 Shelf" by Ramas
  https://sketchfab.com/3d-models/hello-neighbor-2-shelf-d0324955d63a486f9d019ff17502893c
- "Hello Neighbor 2 Window" by Naufal Zx
  https://sketchfab.com/3d-models/hello-neighbor-2-window-d61f72de82e94794ad16c277cbc71ab3
- "HELLO NEIGHBOR 1 ⋮ HN1 ⋮ ACT 3 NEIGHBOR HOUSE" by XXT123 or 小T屑唔
  https://sketchfab.com/3d-models/hello-neighbor-1-hn1-act-3-neighbor-house-404ea05b66fa49a983b3585716f1d75f
- "Hello Neighbor Alfombra" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-alfombra-c026790a8d884977b8d2f69651dcdd14
- "Hello Neighbor alpha 1.5 Bookcase" by GeorgeZemtsov
  https://sketchfab.com/3d-models/hello-neighbor-alpha-15-bookcase-22ee0ca14189486aae208cd3dee1f272
- "hello neighbor - Armchair" by Youthful strawbewwy
  https://sketchfab.com/3d-models/hello-neighbor-armchair-8526382277ac4a9bb34274c162099b9f
- "Hello Neighbor Bath" by Smaol3000 (SKETCHFAB Standard)
  https://sketchfab.com/3d-models/hello-neighbor-bath-40dadb780ceb4d16b27f867ce94c5140
- "Hello Neighbor 2 Alpha 2 - Bathroom Sink" by helloguestglazer48
  https://sketchfab.com/3d-models/hello-neighbor-2-alpha-2-bathroom-sink-109e2ea7e61545e99f51513bd0cb8539
- "Hello Neighbor Bear" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-bear-b287d4df2dcb44a89703ef01809e73b2
- "Hello Neighbor Bed" by helloguest897
  https://sketchfab.com/3d-models/hello-neighbor-bed-5317d89521414ce6b6dbb1311a3decdb
- "Key | Hello Neighbor" by сливер hn?
  https://sketchfab.com/3d-models/key-hello-neighbor-32b76e6190b545ab9bae55a7aabab2eb
- "Lock | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/lock-hello-neighbor-645763ad45574aa9970fa7d4c9e31da1
- "Hello Neighbor Bowling Ball" by rydernewman16
  https://sketchfab.com/3d-models/hello-neighbor-bowling-ball-a91f22c205de4589b982637df787aa90
- "Hello Neighbor Renovated - Box" by Vicious
  https://sketchfab.com/3d-models/hello-neighbor-renovated-box-2d740572835f432fac85d9d0a6478236
- "Hello Neighbor Box Wood" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-box-wood-35274fdae841447188286d3c4c464d63
- "Hello Neighbor Broom" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-broom-ef6e151655ad4d64bb55aeedbff17b63
- "hello neighbor cake" by mmm
  https://sketchfab.com/3d-models/hello-neighbor-cake-24a9b01631ee46b3a78aa4d5afcb962f
- "Hello Neighbor Cake birthday" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-cake-birthday-36c8600917094ef6ac8d74af226f0836
- "Car Key from hello neighbor" by mmm
  https://sketchfab.com/3d-models/car-key-from-hello-neighbor-ee7ae8736f8549d1b6d6917dd0c2ae0b
- "Hello Neighbor Carpet blue" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-carpet-blue-60effb495ca64db8b443d53c59e53cb2
- "Hello Neighbor Chair" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-chair-c7bd2e0b18fd4fff87bfd8d8cdc0b2b0
- "Hello Neighbor Chair" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-chair-c7bd2e0b18fd4fff87bfd8d8cdc0b2b0
- "Hello Neighbor cupboard" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-cupboard-92f3c3b315c34a4aa752430eff9ef6f3
- "Hello Neighbor drawer" by mmm
  https://sketchfab.com/3d-models/hello-neighbor-drawer-577b19a379a34cae9dec29c9ca141606
- "hello neighbor escalator" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-escalator-2fdef3f167464d54a17de77e230be435
- "Hello Neighbor Family Photo" by Kriz Faerson
  https://sketchfab.com/3d-models/hello-neighbor-family-photo-1084594945ed44e983bbb667dcca68cc
- "Hello Neighbor Flash Light" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-flash-light-47bc650c98d34fe7bea5ca8aba63166f
- "Hello Neighbor Gate Gabinet" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-gate-gabinet-11ac1b2931704c839264c2886586cfd8
- "Key | Hello Neighbor" by сливер hn?
  https://sketchfab.com/3d-models/key-hello-neighbor-32b76e6190b545ab9bae55a7aabab2eb
- "Lock | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/lock-hello-neighbor-645763ad45574aa9970fa7d4c9e31da1
- "Hello Neighbor Guitar" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-guitar-4a41166ca9b143868a694bb5a970ebb5
- "Hello Neighbor Hanger_hook" by helloguest897
  https://sketchfab.com/3d-models/hello-neighbor-hanger-hook-af56db5926794616b941241c1b9d27b4
- "Hello Neighbor Houses" by AdamNeverStopsGaming
  https://sketchfab.com/3d-models/hello-neighbor-houses-2829dfa342294138b8eccc01a08b75d3
- "Juice | Goods_3 | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/juice-goods-3-hello-neighbor-2f0032b294124e5e938a03296110ad4a
- "Hello Neighbor Player Key Lock" by VoltZps
  https://sketchfab.com/3d-models/hello-neighbor-player-key-lock-2b6c6a20e1ce4ed1b1c2998ac6cf11ee
- "hello neighbor keycard lock" by mazentourky2013
  https://sketchfab.com/3d-models/hello-neighbor-keycard-lock-7947fe915f9f49dbac81107b8fd1f956
- "hello neighbor ladder" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-ladder-3e1ceef0b671459bb0b0d7af1da161f5
- "Lamp - Hello Neighbor" by Kriz Faerson
  https://sketchfab.com/3d-models/lamp-hello-neighbor-486db05de2394350884b355bba3502b2
- "Switcher_2 | Lever | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/switcher-2-lever-hello-neighbor-8f040ddc68ff4335befe5c1f6080ad48
- "Hello Neighbor Light" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-light-fb487914881d49a59a7deae6feb5fa86
- "hello neighbor locker" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-locker-ef17c2b5dd2e4b4680d3122a0651ae9a
- "Locker (remodeled)" by Кіт Васько
  https://sketchfab.com/3d-models/locker-remodeled-1ba900c7b9ea4867889c2adae35ace7a
- "Hello Neighbor Lockpick" by Youthful strawbewwy
  https://sketchfab.com/3d-models/hello-neighbor-lockpick-e3e12058aebf46419670bba49d28f4d1
- "Hello Neighbor - Lost And Found Box" by Youthful strawbewwy
  https://sketchfab.com/3d-models/hello-neighbor-lost-and-found-box-921be160273e47ec8e64add022b476f0
- "Hello neighbor Magnet Gun" by mmm
  https://sketchfab.com/3d-models/hello-neighbor-magnet-gun-1f6ab0d618df48ad9b23dac5ab857d7f
- "Hello Neighbor - Mannequin" by Userman Filtery
  https://sketchfab.com/3d-models/hello-neighbor-mannequin-07e18bb52832458485070e85c34b0820
- "Hello Neighbor | ManTrap" by ErieGuestStudios
  https://sketchfab.com/3d-models/hello-neighbor-mantrap-44f2de1de252414ab0c1fe2c31a3d897
- "Hello Neighbor Missing Poster" by Kriz Faerson
  https://sketchfab.com/3d-models/hello-neighbor-missing-poster-83bf076865dd434283a20e109f92fc15
- "Hello Neighbor Mr. Peterson (HN RELEASE)" by Спасибо большое!
  https://sketchfab.com/3d-models/hello-neighbor-mr-peterson-hn-release-367d8e7c1a8d43928967918b0c788389
- "Nail | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/nail-hello-neighbor-d719faa0fe9d4bc7a3a04a3bfe75b893
- "Hello Neighbor - Nicky's House (Alpha 2)" by Userman Siliterry
  https://sketchfab.com/3d-models/hello-neighbor-nickys-house-alpha-2-aa7f61cf712043f4bda2c88be3a0e6ce
- "Hello Neighbor Objects" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-objects-e11e0a75f1fb4e14872c2c345c067291
- "Hello Neighbor OldArt Commode" by VoltZps
  https://sketchfab.com/3d-models/hello-neighbor-oldart-commode-ade871dce49046528577c8acd04e71d1
- "Hello Neighbor OldArt Cupboard" by VoltZps
  https://sketchfab.com/3d-models/hello-neighbor-oldart-cupboard-d9978c73b2c6450ea1e251318d373836
- "Picture Hello Neighbor" by Kriz Faerson
  https://sketchfab.com/3d-models/picture-hello-neighbor-d25004eac8ee41c7a6565e60809e1996
- "Picture Oval | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/picture-oval-hello-neighbor-c41bc28a704c44aeadce33079a88483c
- "Picture Rectangle | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/picture-rectangle-hello-neighbor-71c3ff7c174746ffaa258ba8597acc34
- "Plank" by Kolbaca
  https://sketchfab.com/3d-models/plank-7f6bd7c6ff9141d4b8bb8771a7911913
- "Hello Neighbor Post" by Smaol3000 (SKETCHFAB Standard)
  https://sketchfab.com/3d-models/hello-neighbor-post-49a5acc08c2c4e7aac003d4adac7a71f
- "Hello Neighbor Rack" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-rack-392bdaec3a2e484d9a249e8cacd63614
- "Hello Neighbor Renovated - Bed" by Vicious
  https://sketchfab.com/3d-models/hello-neighbor-renovated-bed-3f43159486f74cb6af560383096e3f64
- "Hello Neighbor Car" by v4868684
  https://sketchfab.com/3d-models/hello-neighbor-car-550212f90e464ad6a7cf6c5ad2d29ac8
- "Hello Neighbor RR Key Lock" by VoltZps
  https://sketchfab.com/3d-models/hello-neighbor-rr-key-lock-df051a2478ed4fe7b704b2211a108f8a
- "HN1 - Fear School (Alpha 4, 2nd Proto)" by Userman Filtery
  https://sketchfab.com/3d-models/hn1-fear-school-alpha-4-2nd-proto-8b7523d1786a4be0adf6f2837f7dcabd
- "hello neighbor school clock" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-school-clock-d05d25f8d4ef4022b37a99e197d6ee06
- "hello neighbor sheet sofa" by Smaol3000 (SKETCHFAB Standard)
  https://sketchfab.com/3d-models/hello-neighbor-sheet-sofa-2c6297eee2284af1a55fc57543758d50
- "Hello Neighbor - Shovel" by Youthful strawbewwy
  https://sketchfab.com/3d-models/hello-neighbor-shovel-96e2d56b412a47308faa5b694f247298
- "Hello Neighbor Sofa" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-sofa-cc2dd8f0d4f646f89c31297cfc7df817
- "Hello Neighbor Table" by helloguest897
  https://sketchfab.com/3d-models/hello-neighbor-table-82367297e91a4637b22b345fe020fbdb
- "Hello Neighbor Table Tv Act 1" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-table-tv-act-1-6023cb4fe2b54f1690802e97d71b6bc6
- "Hello Neighbor VR - Toilet" by helloguestglazer48
  https://sketchfab.com/3d-models/hello-neighbor-vr-toilet-bb12c76f1be84fb69e38d19971c3e443
- "Hello Neighbor Toy Truck video game news" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-toy-truck-video-game-news-dc3300c82c8b43498ba62e2699bc39d9
- "Train" by weses
  https://sketchfab.com/3d-models/train-9bb2eeb94ad142aba328a14892dfdced
- "Hello Neighbor Trapdoor" by mmm
  https://sketchfab.com/3d-models/hello-neighbor-trapdoor-99afad36e37d49059bd7f3189c42df26
- "Hello Neighbor Tree" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-tree-7606e2825e5a424ebdfa1982c292db2a
- "Hello Neighbor TV" by juandavidchibuque
  https://sketchfab.com/3d-models/hello-neighbor-tv-9d3be02953db4e48b2474eff27f37132
- "Hello Neighbor Vase Remake (OldArt)" by RunBobFun
  https://sketchfab.com/3d-models/hello-neighbor-vase-remake-oldart-3a989ee258fc4cfbb947bd2181c132e4
- "Hello Neighbor Wall Lamp" by Juandaneitor master
  https://sketchfab.com/3d-models/hello-neighbor-wall-lamp-d90f2d16f07c43fc885321aea4dd1a69
- "Key | Hello Neighbor" by сливер hn?
  https://sketchfab.com/3d-models/key-hello-neighbor-32b76e6190b545ab9bae55a7aabab2eb
- "Lock | Hello Neighbor" by sliver??
  https://sketchfab.com/3d-models/lock-hello-neighbor-645763ad45574aa9970fa7d4c9e31da1
- "кухня проба стиля Pre Alpha 2" by GeorgeZemtsov
  https://sketchfab.com/3d-models/pre-alpha-2-ff0cb90355bf43c0a40dc6954e4617e5
- "Nicky Roth car beta (No Boxes)" by PuppetShorts
  https://sketchfab.com/3d-models/nicky-roth-car-beta-no-boxes-b8ae192232aa4feaa112b79bb5b3bf8d
- "Peanut Butter" by KKarlie
  https://sketchfab.com/3d-models/peanut-butter-c76c5972b4ff4517ab03539cfadef99c
- "Project: Bear5 (Old texture's back)" by Fronic Fazgehog™
  https://sketchfab.com/3d-models/project-bear5-old-textures-back-6c57a127b3854c8abfb51dc6053204f3
