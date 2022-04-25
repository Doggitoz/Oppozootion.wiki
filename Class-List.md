List of classes and description Submitted. Find all the common ones that are necessary. Define what they will do and what they will be actually NAMED.

---  

* StartCanvas     
This script controlled the starting menu screen that gave the options to start, exit, and read the rules. This main addition to this script is the option to toggle the rules screen
* HUDCanvas     
HUDCanvas communicated between the elements of the UI that displayed important information such as players score and time left in their turn and the game manager.

---

* PlayerScript  
 This script controls the physical location of the cards in a player's inventory. It updates with every card that is added to and taken out of a player's inventory.
* DrawArea  
 This script controls creating new Animal and Bundle cards for player's to take from. If a card is taken from the Draw Area, then at the end of that player's turn, it will draw new ones to replace the taken cards.
* HoverScript  
 This script determines whether a card is being hovered over by a player. If a player clicks on that card, it will determine who clicked on it and begin the process of moving that card to the correct player's inventory.
---

* BundleScript  
This script creates the bundles that player's are racing to compete. It determines the type of animals and the number of those animals needed to complete the bundle and earn points.
* AIScript  
This script determines what move the AI players will take on their turn. An AI can draw 2 animal cards or draw a bundle card, and complete a bundle on their turn. AI player's are more likely to draw animal cards as needed.

---

* CamSwtich  
Switch the camera angle when the player press either "1" or "2" on the keyboard.
* ScriptableObj   
Creates the scriptable objects for the animals 
* Inventory     
A system that keeps track of what a player's card has, and has the ability and add/remove cards to players.


