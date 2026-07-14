This is a space invaders clone written using the local AI model Qwen3-Coder-Next.

Access it at: https://jimliddle.github.io/qwen3-coder-next-spaceinvaders/

This was fusion coded on Mac Mx5 Pro 128GB RAM. The model is the 80B Q8 version.

I did provide the example of the Galaxians clone that is available in my repo.

I hit some issues that the model did not know how to correct and I had to tell it the issues after examining the code. You can see what these were below:

It is not failing because of file:// restrictions. It is failing because the  script has normal JavaScript/runtime bugs that are hidden when launched by double-click because there is no visible 
    console.                                                                                                            
                                                                                                                        
    At space-invaders.html:631, the code does this:                                                                     
                                                                                                                        
    canvas.addEventListener('mousedown', handleInput);                                                                  
                                                                                                                        
    But canvas is declared later at index.html:635:                                                            
                                                                                                                        
    const canvas = document.getElementById('gameCanvas');                                                               
                                                                                                                        
    Because const variables are in the temporal dead zone before their declaration runs, this throws:                   
                                                                                                                        
    ReferenceError: Cannot access 'canvas' before initialization                                                        
                                                                                                                        
    That stops the script before ctx, init(), and requestAnimationFrame(loop) are created. The earlier window.keydown   
    listener was already registered, so pressing Space can still call startGame(), hide the menu, and set state to      
    playing. But the game loop was never started, so nothing playable happens.                                          
                                                                                                                        
    There is also a second bug waiting behind that one:                                                                 
                                                                                                                        
    At space-invaders.html:530, draw() reads player.y unconditionally:                                                  
                                                                                                                        
    for (let y = player.y; y < CANVAS_HEIGHT; y += 20) {                                                                
                                                                                                                        
    But before the game starts, player is still null. Once the canvas declaration issue is fixed and the loop actually  
    runs on the menu screen, this would throw:                                                                          
                                                                                                                        
    TypeError: Cannot read properties of null                                                                           
                                                                                                                        
    And there is a gameplay bug:                                                                                        
                                                                                                                        
    The UI says Space fires, but no code fires on Space during play. The keydown handler stores keys[e.key] = true; for 
    Space, e.key is usually " ", not "Space". Also Player.update() only checks left/right movement and never calls      
    player.fire() from keyboard input.                                                                                  
                                                                                                                        
    How To Fix It                                                                                                       
                                                                                                                        
    1. Move these lines before any use of canvas or ctx:                                                                
                                                                                                                        
    const canvas = document.getElementById('gameCanvas');                                                               
    const ctx = canvas.getContext('2d');                                                                                
                                                                                                                        
    They should be near the top of the script, before input handlers are attached.                                      
                                                                                                                        
    2. Do not read player.y unless player exists. Either move the grid drawing into the playing/gameover block or guard 
       it:                                                                                                              
                                                                                                                        
    if (player) {                                                                                                       
      for (let y = player.y; y < CANVAS_HEIGHT; y += 20) {                                                              
        ctx.beginPath();                                                                                                
        ctx.moveTo(0, y);                                                                                               
        ctx.lineTo(CANVAS_WIDTH, y);                                                                                    
        ctx.stroke();                                                                                                   
      }                                                                                                                 
    }                                                                                                                   
                                                                                                                        
    3. Implement Space firing during play, using e.code === 'Space' or a normalized key map:                            
                                                                                                                        
    window.addEventListener('keydown', e => {                                                                           
      if (e.code === 'Space') e.preventDefault();                                                                       
                                                                                                                        
      if (gameState === STATE.MENU || gameState === STATE.GAMEOVER) {                                                   
        startGame();                                                                                                    
        return;                                                                                                         
      }                                                                                                                 
                                                                                                                        
      keys[e.code] = true;                                                                                              
                                                                                                                        
      if (gameState === STATE.PLAYING && e.code === 'Space') {                                                          
        player.fire();                                                                                                  
      }                                                                                                                 
    });                                                                                                                 
                                                                                                                        
    window.addEventListener('keyup', e => {                                                                             
      keys[e.code] = false;                                                                                             
    });                                                                                                                 
                                                                                                                        
    Then update movement checks consistently, for example keys.ArrowLeft, keys.KeyA, keys.ArrowRight, keys.KeyD.        
                                                                                                                                                                                                                    

⏺ Thank you for the detailed debugging. You're absolutely right - there are several runtime bugs in the code. Let me fix
  them:

  Read 1 file (ctrl+o to expand)

⏺ I can see the issue clearly now. The canvas and ctx variables are declared at lines 635-636, but they're used by input
  handlers attached at line 631. Let me fix all three bugs:

  And then after this there were still issues as per below:

   You did not fix the game design/model.                                                       
                                                                                                                        
    The biggest issue is the alien formation math.                                                                      
                                                                                                                        
    In index.html:379, aliens are created like this:                                                           
                                                                                                                        
    const startX = -row.count * 25;                                                                                     
    aliens.push(new Alien(row.type, startX + i * 35, row.yOffset));                                                     
                                                                                                                        
    Then in index.html:274, that value is treated as a grid column and multiplied again:                       
                                                                                                                        
    this.x = formX + this.gridCol * (this.w + 8);                                                                       
                                                                                                                        
    So instead of placing aliens at pixel offsets, it creates huge coordinates. Example: first green alien gets gridCol 
  =                                                                                                                     
    -200; with sprite width about 21, its x becomes roughly:                                                            
                                                                                                                        
    formX + -200 * 29 = about -5680                                                                                     
                                                                                                                        
    Most of the formation is far off-screen. That is why it does not resemble recognizable Space Invaders. The reference                                                                                                             
    index.html:781 does this correctly: it calculates pixel offsets once and then uses them directly, not multiplied a  
    second time.                                                                                                        
                                                                                                                        
    The top text overlaps because the HUD is drawn twice in competing places:                                           
                                                                                                                        
    - Canvas HUD draws score at y 25, high score at y 45, and level at y 28 in space-invaders.html:565.                 
    - DOM overlay #level-indicator is also shown at top: 20px in space-invaders.html:115 and made visible in space-     
      invaders.html:608.                                                                                                
                                                                                                                        
    So you get a canvas-rendered LEVEL 1 around the same vertical area as a DOM-rendered LEVEL: 1, plus score text      
  nearby. The reference file avoids this by keeping the gameplay HUD on the canvas and hiding the overlay during play.        
                                                                                                                        
    There is also a “not Space Invaders” conceptual mismatch: this is closer to a Galaga-style diving-alien game. Aliens                                                                                                                
    randomly dive in index.html:490, but classic Space Invaders has block formation movement, edge descent,    
    bunkers, and enemy shots from the formation. The prompt/skill let you preserve the reference’s “Galacticons/    
    Galaga” design patterns, so it made the file playable but not faithful to Space Invaders.                           
                                                                                                                        
    Fixes:                                                                                             
                                                                                                                        
    - Change alien positioning so constructor stores pixel offsets directly, and Alien.update() uses formX +            
  this.gridX, not gridCol * width.                                                                                              
                                                                                                                         
    - Replace the formation with rows centered on the canvas, using totalWidth = (count - 1) * spacing.                 
    - Remove the DOM #level-indicator during gameplay or stop drawing level on the canvas. Use one HUD system, not      
  both.                                              
  - remove random diving and implement formation marching, edge drop, alien        
  firing, and shields/bunkers.                                                                                              

⏺ You're right - I fixed the runtime bugs but preserved bad gameplay design choices from the original code. Let me fix
  the alien positioning math, HUD issues, and create a more authentic Space Invaders feel:

  After this the fixes were good and the game was fine.
