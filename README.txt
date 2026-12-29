GLASS HOUSE EXPLORER  (Unreal Engine)
A playable version of your circular glass house: walk around, open doors, sleep, pet animals,
swim in the river and switch camera views.

PLEASE NOTE FIRST
This project has NOT been compiled or run inside Unreal Engine yet. It was written and
syntax-checked outside Unreal. If you see red errors, copy them and send them to me.


WHAT YOU NEED
- A Windows PC with a modern graphics card (an RTX 2060 or better is a good target),
  16 GB RAM or more, and about 100 GB of free disk space.
- Epic Games Launcher, then Unreal Engine 5.4 (free for this kind of use).
- Visual Studio 2022 Community (free). In its installer tick
  "Game development with C++".


SETUP (first time only)
1. Unzip this folder somewhere with a short path, for example C:\Projects.
2. Double-click GlassHouseExplorer.uproject.
   When it says modules are missing and asks to rebuild, click Yes and wait.
   If the rebuild fails: right-click the .uproject file > Generate Visual Studio project files,
   open GlassHouseExplorer.sln, and choose Build (Development Editor, Win64).
3. Add the man (free, comes with Unreal):
   Content Browser > Add > Add Feature or Content Pack > Third Person > Add to Project.
   Without this step the man is only a simple placeholder shape.
4. Build the world:
   Tools > Execute Python Script > Content/Python/setup_glasshouse.py
   Wait for "[GlassHouse] DONE" in the Output Log (Window > Output Log).
   The first run takes a few minutes. You can safely run it again.
5. Press Play (Alt+P), then click inside the game window.


KEYBOARD AND MOUSE
  W A S D / arrows   walk
  Mouse              look around
  Shift              run
  Space              jump, get up, climb out of the river
  C                  sit / stand
  E                  use the thing in front of you
  V                  next camera view
  Tab                next room camera
  Mouse wheel        zoom
  1 2 3 4 5 6        Master bedroom, Living room, Kids room, Kitchen and dining,
                     Study, Guest bedroom
  7 / 8              front entrance / back entrance
  9 / 0              upper floor / river garden

CAMERA VIEWS (press V)
Third person, over the shoulder, first person, drone from above,
room cameras (16), and a camera circling the house.


WHAT YOU CAN DO
- Doors: press E. The two entrance doors and six room doors swing away from you.
- Beds: press E to sleep. Time moves fast, the sun sets and room lights come on.
  Press E or Space to wake up.
- Chairs and sofas: press E or C to sit.
- Animals: walk up slowly and press E to pet a deer or rabbit (it then follows you),
  or to feed a duck. If you run at deer or rabbits they run away.
- River: wade, swim in the deep parts, and let the current carry you.
  Push floating objects with E.


REAL ANIMALS (optional)
The project ships with simple stand-in animals. For realistic ones:
1. Get an animated animal pack from Fab (fab.com). Check the price and licence before adding it.
2. Add it to this project.
3. Run setup_glasshouse.py again. It looks for animal meshes with names such as
   deer, rabbit, duck, fish, crow or bird, and swaps them in.
If an animal faces sideways, select it and change "Mesh Yaw" in the Details panel.


HONEST LIMITS
- Stand-in animals are basic shapes with simple movement.
- Sitting and sleeping are posed, without smooth get-up or lie-down animations.
- The water has floating, current, swimming and moving ripples. It is not a full
  fluid simulation (no splashes or waves reacting to you).
- On a slower PC, lower the quality: Settings > Engine Scalability Settings.


IF SOMETHING GOES WRONG
- Compile error: send me the lines that contain "error" from Saved/Logs.
- Script error: send me the red lines from the Output Log.
