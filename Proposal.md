```
##Background

DDR is a classic arcade game that challenges players’ rhythmic skills and coordination. A series of arrows in the cardinal directions fall from the top of the screen, and strike “collection bar” at the bottom of the screen in time with the music. The user must press the corresponding arrow key on the keyboard at the precise moment the falling arrow strikes its receptacle at the bottom of the screen. If the user successfully handles the impact event (presses the correct key at the correct time), they will be rewarded. Conversely, if the user presses the wrong key or misses the timing, a penalty will be accrued. The game ends when either the player makes it through the song (win) or when too many penalties are accrued (loss).


##Functionality and MVP

Start and quit game functionality
Falling arrows from top of screen at set intervals (based on the BPM of audio track)
Key handling with arrow keys (or potentially WASD keys)
Reward or penalize user based on input correctness
Win or loss game functionality
Bonus: varying difficulty levels (faster arrow deployment)

##Architecture and Technologies
* `Javascript` for game logic
* `HTML5 Canvas` for rendering the game board

##Wireframe
[Wireframe](https://www.lucidchart.com/invitations/accept/c27a6c8e-c3cc-4627-9540-e689f5e110bd)

##Timeline
Day 1: Create basic file structure. Setup entry file and Canvas--configure webpack. Create Game.js and Arrow.js and begin basic game logic. Pick an audio file to use for gameplay. 
Day 2: Flesh out arrow class details more thoroughly--build out key handling, positions on Canvas, etc. Get arrows to fall at specified intervals (first will build normal difficulty). Write to start and quit functionality.
Day 3: Write Gameview.js to render board nicely in the browser. Implement win / loss functionality and lives.
Day 4: If time, set additional arrow deployment intervals for variable levels of difficulty.
```
