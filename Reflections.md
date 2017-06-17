# Group Reflection:

In this assignment, we decided to create a text-based RPG that utilized buttons and timers in order to function, and when viewing the final project, it may be concluded that we did realize a vast majority of the goals we set out to achieve in the analysis phase. In the end the code did work, as the program was able to run properly and perform many of the functions it was supposed to.

## The functions that were achieved include:
### Game Mechanics:
> Able to save game data into text file.
> Able to encrypt and decrypt save data for use.
> Able to AutoSave.
> Implemented Menu page, and user sign in.
> Allowed for debug file, where username is "debug" and password is "WWSSADADBABA", which gave a very large amount of resources
### Inventory:
> Ability to add a new item to the inventory once received.
> Sorting of current inventory items by type and level, so that the high damage weapons are placed first, healing items second, and the rest of the generic items are sorted by item code.
> The clearing of inventory on the player during the expedition once the player dies.
### Map interaction on the Dusky Path:
> Calculating drop rates from the environment and from enemies, utilizing the ItemDrop class in order to package the data needed to randomize loot.
> Randomizing enemy encounter rates using a simple random number generator.
> Periodically allowing the player to continue exploring or go back to base.
### Combat:
> Manipulation of Player and Enemy health in the game, so that combat may be achieved.
> Implementation of turn-based combat system.
### Enemies:
> Enemies are able to be added by adding them to the Enemy text file.
### Resource Management:
> Automatic resource gathering.
> Able to allocate villager jobs.
> Able to build weapons and perform upgrades.
---
Thus, the above list of functionalities of this program displays the effectiveness of the program and how it does indeed implement a majority of the goals that were outlined from the beginning.
	
However, not all of the features outlined in the initial design were implemented, partly because they were not feasible to implement in the given time frame of the project. For example, it was stated in the initial design that the game would have story events and would go through scripted encounters, however as development went on, it was discovered that that would be too much to implement. It was discovered that each event would consist of a series of random encounters and loot drops, so eventually that idea was scrapped in favour of general exploration, with completely random encounters and drops, rather than a pseudo-story mode that would have been more difficult to implement. In addition building unlocks were also not implemented as it would be difficult to change the display repeatedly every time new options were unlocked, and it would be tedious to implement if statements in a very large portion of the code to account for if an item is unlocked or not. To simplify the coding and the gameplay process, it was decided to have all items unlocked from the very beginning, rather than implement a tedious unlocking system. However, save for these 2 features, every other item stated in the initial design was implemented in the final product. So, while some parts of the initial design were not appropriate - such as the over complication of exploration and item usage - the rest was feasible and implemented successfully. 

Some features and classes were also added during the coding process, after the design stage, when it was realized certain aspects of the code could be simplified and packaged better. One of the main examples is how ADuskyPath class managed all the fights and encounters during expeditions, when before the design was to incorporate subclasses to manage the events. However, with the removal of scripted events, it was far easier to simplify the code to streamline the exploration process. In addition, the ItemDrop class was also added during the coding stages, when it was not included in the design stages, as it was discovered that packaging the random generator aspects of items into a single object made it far easier for monsters to give loot and for the player to chance upon loot while exploring. Thus, the random generation was incorporated into an object-oriented design, so as to package data together to make it easier to manipulate. Thus, the initial design did not account for all the features that would be in the code, and was often inefficient and overcomplicated for what was expected, which resulted in some changes in the final product. 

In addition, given more time, a difficulty modifier may be added to the program in order to manipulate the constants of the GameMechanics class, to make the game easier or harder depending on the player’s wishes. Other extra features that may be added to the program are:

> Including special enemy bosses that appear very rarely, which may be implemented by creating a special enemy array in the GameMechanics class called “special enemies”, and manipulating the random generator behind encounter rates.

> Creating special game modes to access game files to give the player an added advantage when playing (aka cheat codes)

Overall though, the project was a success with the final product being a fun, text based RPG that allows the player to relieve their boredom. As it implemented all the necessary features stated in the initial design, while adding new parts to the design along the way, it can be stated that this final product does indeed work and is a success. 


***

# Raghav’s Reflection:

In the initial stages of this project, when we were deciding what we were going to do, we wanted something that would express our abilities as computer programmers as well as something fun that we could look upon in pride after this project was completed. Thus, it was decided that we would create an RPG - a game genre all of our group members loved with just the right amount of challenge to show what we were capable of. 

One of the main problems I believe we encountered was our desire to create as many features as possible. While enthusiasm and ambition is usually a good thing, when working on a project, having unrealistic expectations can be very bad for later on. As a result, we overestimated the amount of features we could implement into the program, such as building unlocks or story scripted events. I even coded a few story events, but midway through, we decided that this process was going to be too drawn-out, and we would get  the same experience if we just used a random generator to generate encounters instead. As such, that decision was one of the main sources of changes to our initial design. The only other major change to design was the decision to remove building unlocks, as that would create a massive hassle to incorporate into almost every class. When considering the massive scope of our project, having a feature that would have to be a part of everyone’s design and would have to be considered every step of the way would be a hassle, and ultimately interfere with game testing and coding. However, despite our lofty expectations, the final product did indeed incorporate almost all the feature we outlined in the initial design, and plays similar to what was envisioned when we started this project, save for a few features that would be too difficult to implement. 

In addition, group division was also somewhat of a problem. Due to the complex nature of Java GUI, only one group member, Shawn, was capable of incorporating this aspect into our design, and thus he was given the brunt of the work to meld our code into the final version of the game, as he was the only one capable of making the interface to test our code. Thus, the work division could been a bit better, however we were limited because of the nature of our GUI-based design. Overall though, the rest of the 4 of us divided the work fairly well, with Michael and I working together on the Fight, ADuskyPath, GameMechanics, and the classes that related to those functions, while Ian and Tong Li worked on Entity, Item, Loot, Workers, and the classes and subclasses related to theVillage’s functionality. 

However, the overall work completed as a group was very well done, with the stages all being delivered on time, and the work divided in such a way that there was always something being done so we as a group could meet the deadline. For example, during stages 1 and 2, Shawn happened to be building the base of the GUI, while the rest of us were able to focus on the write-ups and the planning of the project. All very important tasks, but performed in such a way that we as a group could advance the work done and achieve the goals that we set out to do on time. Overall, although the work could have used better division of labour, we as a group did accomplish the task we set out to do, and made a product that we could look on with pride. 

# Shawn’s Reflection:

One of the most important additional feature in our summative project was the incorporation of the GUI system into our game. Its integration with other classes was one of the most difficult problems we encountered but was well worth the effort. Providing a graphical display to our program, the user interface is much more readable allows for much better interactions. Rather than scrolling through a long list of commands to make a selection, the GUI button system allows for users to make their selection at a click of the mouse. Additional checking allows for buttons that should not be executed to be disabled, i.e. the button for dropping an item from your inventory will be disabled when the amount reaches 0; there is nothing left to drop. Through disabling unusable buttons, the GUI interface both promotes the safety of the program by preventing illegal inputs and allows the user to have a better idea of possible and impossible operations. Unfortunately due to time constraints, not all buttons was able to have this system in place. Some buttons in the main display for purchasing upgrades and weapons will not be disabled when the player has not enough resource. However, a pop up text upon lingering the mouse over the button compensates for this problem by displaying the required resources. This pop up text also serves as additional information by displaying data for each of the jobs a villager can have.
 
The final summative project has been a great challenge. Planning to design a game, the difficult level increased exponentially when we decided to implement a GUI interface. While numerous difficulties arose from the decision, the end project was something that we can be proud of as an the final challenge in high school. 
 
Due to a game’s design, functions are either extremely simple or extremely difficult. A function operated by 1 class only is simple to program. The lack of interactions allow for an simple design of the code and an easy debugging session. Writing a method to update an array by checking for null elements or 0 elements is always easy. However, more complex function tend to require the collaboration of numerous classes with input from GUI systems, generating significantly more difficult problems. Allowing different classes or sometimes even different objects of the same class to interact under the command of a GUI button often leads to long and tedious debugging sessions and errors that resulted seemingly out of nowhere. The nature of the class interactions allow for errors in a seemingly unrelated class to carry over undetected and cause problems in code that works fine.
 
Despite the difficulties, deadlines for the project was always met on time. Our group was able to complete each of the stages on time. However, this time constraint has also prevented us from fully implementing all of our ideas and a few functions, like difficulty selection, was left out. 
 
The division of work could have been better since we were limited by our lack of experience on team projects and with GUIs. Many components depended on GUI systems to compile and run while the GUI system often required those same components. In addition, each component may also be related to some other class as well. As a result of this chain of interconnected classes, debugging and running the project has became one of the most annoying problems for our group since code may not be present or unupdated, causing errors.
 
I believe the current components of the project best suits our design. Objects are correctly identified as classes and their interactions correctly match our plan. The initial design of the program was very appropriate for the task. Small modifications has to be made to the classes to better accommodate its tasks. For example, in the Loot class, in addition to sorting items, another method is added to remove items from the array that is null or has an amount of 0. 

# Tong Li’s Reflection:

Initially it was hard thinking of what to do because we wanted something that resembled a database yet had an element to it that made it different, and enjoyable. It was between an accounting database or an RPG, and the choice made is what led us to what we have now.
 
In the early stages of development, the idea of what the game was supposed to do was clear, even the UML diagram was not difficult to make, even if some of the arrows were hard to manipulate. The main areas where we ran into issues was during coding. As difficult as it was to write the code it was much worse getting it to compile after merging our work together. Especially since we decided to incorporate a GUI into the game rather than keep it text based.
 
The earlier deadlines were easily reached however as it got later into the project, events, mainly prom kept us from working on it as much as we could have. With some more focus we managed to finish the project on time. 
 
Although we realized that the GUI was an entire different story from the rest of the code, we didn’t realize how much work it was on shawn to merge the code based on the logic in our classes. On top of that there was extensive bug fixing as the codes clashed with who took priority and which method called which class. A better way to divide the workload to have everyone have a sense of the GUI syntax, but difficult to uphold because of time as well as juggling our other subjects. The coding part of the project was done as efficiently as possible to have different people work on different parts of the code while maintaining communication. Occasionally it was difficult to voice ideas as priority was taken for certain aspects of the code and had to update the UML constantly (we reached over version 60). 
 
I think that the time allocated to each part of the project was well organized for a database without GUI, but with the addition of it, we had to pick up the pace. Considering our accomplishments, the time management was very well organized. Unfortunately because of time however, many aspects of the game we wanted to add were cast aside since it would increase the workload many times to account for changes such as a map, and other difficulty levels. 
 
Overall this project was fun to conceptualize and the after product came out amazing, a great way to utilize the grade 12 knowledge we’ve learned thus far and any additions we learned along the way.

# Ian Gu’s Reflection:

Seeing a project evolve from just an idea, and going through each stage of software development was a great learning experience. I learned many things, including not only each stage of software development, but also how to use Github, which I think will be a necessary tool to use in the future.
 
When we were trying to figure out how to incorporate each requirement for our project, it felt forced, but turned out okay as everything just fell in place as we progressed through our designs. Our final design included pretty much everything in our initial design; things like encryptions and save files, and inventory databases and combat features. Speaking of which, the initial design of our program was surprisingly close to our final design. Of course, with the exception of a few changes as well as many of our GUI classes, I was surprised to see that not much else of our initial design has changed. Seeing as many problems are usually discovered when the coding begins, the majority of our code worked without major changes. Given that, it seems that our initial planning was well thought out and planned.
 
The current limitation that our program has is the lack of freedom in our gameplay. Currently, our storyline is linear and when you explore, you may only continue your journey, or return back to the room. If we had more time, or were to add additional features to our program, we would have made our game non-linear, meaning that you may choose where to go, what you want to do, etc.. Other additional features that our game may have had would be to possibly have a final boss, or a goal to work towards. This way, our game wouldn’t feel like endless “farming,” and instead the user would have a goal set in mind.
 
On the topic of deadlines, our group started out fine and met all the deadlines at first, but slowly began to fall days behind the recommended dates. In my opinion, the reason our group fell behind was because of the size of the project we took on. Seeing as we enjoy a challenge, we decided to do something big for our summative, and as a result took on a more than comforting amount of work. Another factor that may have affected our exceeded due dates may have been prom for the grade 12s. As our group is primarily composed of grade 12s, and I am the lone grade 11, I was the only one able to work on the project for two of the days before the due date, with the exception of Shawn who came for one of the days. The work done by each group member was not distributed as evenly as I would have liked, but seeing as it was our first time taking on a task like this, I think it is acceptable. It turned out that because Shawn was our only group member who knew how to do GUI, he had to put everything together to be included in the GUI, which resulted in him doing a huge amount of work. What we could have done differently to avoid this could have been to communicate to him how we could combine each section of our program in a way that makes it easy for him to deal with all the GUI, instead of him putting everything together in a few classes. Other than these two concerns, I think our project components have been managed very well, as each person knew what to do, and was able to complete their component to a good degree of effectiveness.
 
In conclusion, I am grateful for this project, as I learned many useful skills that will be utilized in the future.

# Michael's Reflection:

Initially, the start of the development process was rough. Most of our initial ideas did not meet all the requirements that were set forth. Some ideas that were more complex and matched all of the requirements but were way too complex and would be almost impossible to implement in the time given. We finally arrived at the decision to base our project off of the game “A Dark Room” because of Tong Li’s suggestion. 

It addressed most of our goals and objectives, emulating most aspects of A Dark Room but we left our a few details because of the sheer complexity of implementing them. Some of the data did not work with our design because it was too complex but most of our data from the original game was implemented into the program effectively. The program has a few limitations that the web game achieves such as a map and more complex exploration and is also lacking a few features such as more complex enemies, more variety of weapons 
 
The initial design was very good but might have been too ambitious. 
 
We met most of the deadlines and got our work done.
The work could have been divided evenly and divided, but shawn was the only person who could and was willing to do GUI. He also kept a lot of code to himself on his USB so there were a lot of merge conflicts on Github
