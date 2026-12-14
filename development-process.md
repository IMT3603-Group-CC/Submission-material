# Development process
## Engine strengths and weaknesses
We chose Unreal Engine 5.8 for Chaos Carnival because we wanted to try an industry standard engine, and the team wanted a challenge. Since we were a group of six, we believed this would be achievable. Unreal Engine helped us a lot with assets and map development, because there is a wide range of free assets we were allowed to use. The tools for customizing and editing UI elements are also very powerful. For the HUD, we used UMG Blueprints. Our goal was to follow a Model-View-Controller style architecture, so we wrote all the HUD logic in C++ and did all the visual presentation in the UMG Blueprint.

Unreal Engine also has built-in networking, which Chaos Carnival uses through replication and RPCs. Using it for multiplayer made things easier for us, since we didn't need to write our own network layer. Replication let us sync variables like Tickets and Joker Cards across all clients, and RPCs let a client ask the server to do something. Both features are well documented, which made them easy to learn and helped us make the game more robust.

Finally, we were also curious about using Blueprints, since they are one of the main things Unreal is known for. Blueprints were nice to work with for the visual parts of Chaos Carnival, like the HUD and the tiles. They were also much easier and more user friendly for smaller features, since they are drag and drop. We could see our changes faster than when writing code and waiting for it to build.


Unreal is a powerful engine, and we are proud of the game we ended up making. However, we also ran into some issues. To write code for Unreal, we used the Rider IDE, connected to the engine through the RiderLink plugin. Rider itself was easy to use, but Unreal is a large application (around 50 GB) with many features and packages that the team did not necessarily need. It is also very resource heavy, and Mac users struggled a lot with starting Unreal and Rider, compiling and packaging.

Throughout development, the team tried many different solutions. For example, our first idea for the HUD was a web-based (Chromium) HUD, so that we could build it with HTML and CSS. This approach worked for all developers using Windows on gaming PCs. However, it did not work for Mac users, because it used up all their memory and they could not work on the game. Even though it worked on Windows, the team decided to drop this solution and switch to UMG, since it was holding back the whole project. 

As stated earlier, the team was very interested in using Blueprints, since we wanted to learn a new approach to development. Even though Blueprints were easy to use, building larger logic systems with them was a struggle. Large Blueprint graphs quickly became complex and hard to read, which made it difficult for other developers to add new features. In addition, Blueprints are saved as binary files, so Git cannot merge them. If two developers worked on the same Blueprint at the same time, this created a conflict, and one of them had to throw away their changes and redo the work.


## Planning and communication

At the start of the project we weren't entirely sure how to approach development or how to split the work between us. UE5 was quite complex, and we were still learning how to use it. this made it difficult to judge how much work each task would take, so the workload ended up being distributed differently from what we had originally expected

Once we had a working version of the game board, things became much easier. By that point, we had a better understanding of how the game worked and what we needed to do to implement the remaining features. It also became easier for each of us to take responsibility for specific tasks, which ment we could work on different parts of the game at the same time and learn different things in UE based on intressed.

Initially, we followed the first version of our Game Design Document [(GDD v0.1)](https://github.com/IMT3603-Group-CC/ChaosCarnival/blob/main/doc/GDD.md), which described Chaos Carnival as a multiplayer party game where players move around a carnival-themed board, compete in minigames, sabotage each other and collect Joker Cards while trying to survive. However, as development progressed and we became more comfortable with Unreal Engine, we realised that we wanted to do more with the game than we had originally planned.

We as a team disccused how we could expand the scope of the game and makee it more interactive for the players. We decided to keep the main concept and the core mechanics described in early GDD version while giving ourselves the freedom to explore ideas outside of it. This also gave each of us the opportunity to experiment with the features we were responsible for and develop them in more depth.

One example of this was the Monster Hunt event. In the original GDD, the idea was simply to have a monster enter the board and chase players. During development, we expanded on this idea by introducing three different monsters each with its own behaviour. One chases players, anoher launches them to a different position on the board, and the third blocks certain paths, forcing players to take alternative routes. This made the board more npredictable and gives players more situations to react to during a match.

When deciding which tasks to prioritise, we considered how important they were to the gameplay and how difficult they would be to implement. We regularly met as a group and playtested the game to see how we were progressing. W also used Discord to communicate and setted important decisions in our latest GDD.


<!-- should probably be rewrited -->
Although we wanted to explore more ideas we also had to be realistic about time and effort on what we could achive. Some of the features we had planned turned out to be more time consuming that expected after Discussing this as a group, we agreeed to put them aside as we have a plan to release the game on steam. The priority was on essentials and focus on core gameplay mechanics working so that we could deliver a functional playable game.


## Version control, ticket tracking, and branching
Our C++ code, Blueprints, maps and game assets is stored in repository on GitHub. For larger UE files, we used git LFS. We also used GitHub issues to keep track of what needed to be done, from implementing new features to fixing bugs. Since we were often working on different parts of the game at the same time, we each worked on separate branches. Once a feature or fix was ready, we created a PR to merge it into main branch. This made it easier to work together and helped keep the shared source stable.

An example is the implementation of joker tiles on the game board. We tracked this feature in issue #361 and developed it on the the feat/tile-acitons branch. Before merging, we added an automated unreal engine test called JokerTile to check that the reward system worked as intended. We merged the feature into the main branch through PR #362. Further testing confirmed that landing on an active joker tile awarded exactly one Card without affecting the rest of the players.



## What we would carry forward
We would keep working on feature branches with pull requests, reviews and automated tests, because it kept the main branch stable even when six people were changing the game at the same time. Features like the Joker tiles were tested and reviewed before they reached everyone else, so a broken feature rarely stopped the rest of the team.

Next time, we would change how we handle Blueprints and other binary files. We would agree on who owns each Blueprint before starting a task, or lock the file through Git LFS while editing it. During this project, merge conflicts in Blueprints meant that team members sometimes had to throw away their work and redo it, which cost us time we could have spent on new features.

## Further development
We have already paid the Steam development fee and are planning to release the game on Steam at the end of January. This project turned out bigger and better than what we had initially visioned. It has proven to be very fun and great way of learning cooperation and programming. Therefore we are going to keep developing the game, like adding more mini-games and continuing polishing the game experience.





