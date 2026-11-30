VR mini bowling report:
“Once starting the game the XR interaction simulator may still be active and will need to be disabled before using a vr headset”

To see images and preview report press Ctrl + Shift + V.

Introduction and objective:

For this project, I made a virtual reality mini bowling game using unity. The aim was to create a simple but interactive bowling lane where the player could pick up a bowling ball, aim towards a set of pins and throw the ball to knock them over.
I chose this idea because it allowed me to show the techniques covered in the vr tutorials in my own project. I wanted the game to be straightforward to understand while still showing what I had learned throughout the module. I also wanted to create something that the player could interact with rather than just looking around a virtual environment.
The game has a mini bowling lane within a vr room, six bowling pins and a bowling ball. The player can grab the ball using a vr controller and attempt to knock down as many pins as possible. I also started developing a scoring system so that the player can see how many pins they have knocked down. The overall objective is to create a small bowling experience that is easy to play.

VR setup and environment:

I created the project in unity and used the xr interaction toolkit to test the vr environment. As I did not have access to a physical vr headset at home, I used the xr interaction simulator to test the interactions during development. This allowed me to test some of the main vr features without needing to use an actual headset.
I created the bowling game using a table, bowling lane, barriers, pins and a ball model. I arranged six pins at the end of the lane to create the bowling target. I also had to adjust the positioning to make them fit together properly in the small environment.
One thing I had to consider was making sure the bowling lane and pins were positioned correctly so that the ball could travel down the lane and hit the pins. I wanted the environment to look like a small bowling alley while still fitting into the vr room.


![Bowling scene](ReportImages/BowlingScene.png)
 
VR interactions and physics:

One of the main features of the project was adding the ability to grab and throw the bowling ball. I used the xr grab interactable component to make the ball usable. This allowed the player to pick up the ball using the vr controller and release it to throw it towards the pins.
I added a rigidbody and sphere collider to the bowling ball so that it could interact with the other objects using Unity's physics system. I also used the xr interaction simulator to test picking up, dropping and throwing the ball.
At first, I had difficulties getting the interaction components working correctly. I needed to check the interaction manager references and collider settings. I also had to make sure that the correct components were attached to the ball and controller. After correcting these settings, I was able to grab and throw the ball successfully.
I also added a direct interactor to the right hand controller for close range interaction. This helped me understand the difference between direct interaction and ray interactions.
 

![Bowling components](ReportImages/BowlingComponents.png)

![XR Origin](ReportImages/XROrigin.png)

Scoring system and user interface:

I began adding a scoring system to show the player how many pins they knocked over during each go. I used textmeshpro to display the number of pins knocked down within the game environment.
I created a game manager object to hold the score manager script. The score manager keeps track of the players score and updates the displayed text whenever a point is added. This means that the player can receive feedback after knocking down pins rather than having to count them manually.
I also created a pin fall detector script to detect when a pin has tilted past a certain angle and gives the player a point once that angle is passed. I also used a boolean to make sure that the same pin cannot award multiple points.
I also began developing a restart feature. The intention is to reset the score, return the pins to their original positions and allow the player to play another round without restarting the entire application. This should make the game more convenient to play and allow the player to keep trying to improve their score.


![Score display](ReportImages/Score.png)

![Restart button](ReportImages/ResetButton.png)
 
 
Technical challenges and problem solving:

One challenge I faced was getting the bowling ball interactions working correctly. At first, I had problems with some of the interaction settings, particularly the interaction manager references and collider configuration. I had to go through the components and check that everything was assigned correctly. Once I corrected these settings, the ball could be picked up and thrown successfully.
Another challenge was displaying the score in the correct location. At first, the canvas I used was set to screen space overlay, which meant that the score appeared as part of the players screen rather than as an object within the bowling environment. I changed the canvas to world space so that the interface could be placed in the correct location in the scene.
I also had to think about how to detect when a pin had fallen. Rather than manually changing the score, I used a script to check the angle of each pin. This allowed the score to update automatically when the player knocked pins over.
Testing without a physical vr headset was another challenge. The xr interaction simulator let me test grabbing and throwing, although it was still quite different to actually using a vr headset and controllers. It was useful for development, but testing with real headset would help me find any other issues with the interactions and the overall experience.
Reflection and future improvements
This project helped me develop a better understanding of how different unity components work together to create a vr game. I gained experience with xr grab interactables, direct interactions, ray interactions, rigidbody physics, colliders, C# scripting and textmeshpro.
I also learned that small configuration issues could stop interactions from working, even when the correct components had been added. Testing each feature by itself made it easier to find and solve problems rather than trying to fix everything at once.
There are still improvements I would like to make. I would like to add more sound effects, such as a sound when the ball hits the pins or when the player knocks down all six pins. I would also like to add controller haptic feedback to make the interactions feel more realistic. Another improvement would be adding different bowling balls for the player to choose from, which would give the game more variety. I would also like to improve the scoring and restart interface so that it is easier to use in vr.
Overall, developing the mini bowling game gave me an opportunity to apply the knowledge gained from the vr tutorials in an original project. It also improved my confidence in using unity's interaction and physics systems and in solving technical problems during development. Although there are still improvements that could be made, I feel that the project has helped me understand the process of developing a vr application much better.

