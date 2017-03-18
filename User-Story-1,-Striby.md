## The Card ## 
As a user, I want an easy computer setting that controls how its ships are placed and how the firing order is conducted, so that it will be easy for me to win.

## The Conversation ## 
1. Have the ships placed at the same location each time the game is set to easy.
2. Have the firing order the computer performs in a predictable pattern. 

## The Confirmation ## 
1. Verify each ship is placed a the same location each time. Test: After selecting easy, right-click-inspect the page while firing at the expected locations of each ship. Also provide an output to the terminal window in the IDE of each ship's location and where I'm firing. This will confirm that the ships will be at the same location each time, and that I am hitting them. The test will fail if a ship is nonexistent or in an unexpected location. 
2. Verify that the computer executes a predictable firing order. Test: After selecting easy, utilize the browser's inspect page and the IDE's terminal window for observation of firing coordinates. Observe the loop created for firing and that this firing order is the same each time in multiple games. This will confirm that the firing order is in a predictable pattern. The test will fail if the firing order is performed in an unpredictable pattern.