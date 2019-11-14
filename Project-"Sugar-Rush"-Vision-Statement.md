# ‘Sugar Rush’ Game improvements/enhancements
* Prepare Vision Statement for submission for proposal. Deadline: 06/11/2019
* Set up project CI platform on Azure DevOps. Deadline: (2-3 days)
* Changes to be done (both technical and aesthetic):
   1. Refactoring code add extension point, architect the software to add features. deadline: 
   2. Implement game mode to add score when the player succeeds to pass the correct food. Deadline: (2-3 days)
   3. Implement a survival mode that increases the difficulty as time progresses with no possibility of regenerating player’s health. Deadline: (2-3 days)
    4. Implement a normal game mode where the player can regenerate health, without restrictions to energy. Deadline: (2-3 days)
    5. Add in a settings option to change certain aspects of the game. Deadline: (2-3 days)
    6. Add in a pause feature to the game. Deadline: (2-3 days)
    7. Change home page background and end screen background. Deadline: (2-3 days)
    8. Assess the UI and discuss possible issues and their solutions/improvements. Deadline: (2-3 days)
    9. Proceed with UI improvements as discussed in earlier meeting. Deadline: (2-3 days)
* Additional Features:
    1. Add in-game sound effects
    2. Add in-game music
* Team Composition:
    1. Lee Zong Yang
    2. Michael Wong Geng Wu
    3. B'Jorn Antonio George Sterling
* Communication plan:
    1. Slack
    2. Azure DevOps

![](https://user-images.githubusercontent.com/55528077/68868203-13ca3680-0732-11ea-853e-e63215c6937a.PNG)
![](https://user-images.githubusercontent.com/55528077/68868231-20e72580-0732-11ea-9344-9418a478a6d9.PNG)
![](https://user-images.githubusercontent.com/55528077/68868269-35c3b900-0732-11ea-8afd-c6cb8fc45e13.PNG)

# 1. Executive Summary

Even though many studies have shown that physical exercise is important for children’s growth but some types of arcade games are able to stimulate ad soothes the mind in ways that routine exercise cannot. Hence, the team decided to develop an arcade-style game that is able to not only provide entertainment to the people but at the same time helping the people to improve their coordination as well as their reaction to different game play. The game is named as sugar crush as it works by fetching the sugar to the customers based on their own preferences. In this project, the team will use Disciplined Agile Delivery (DAD) approach to work together and the team is given 4 weeks to complete the task assigned. The team will have daily scrum meeting to update on the progress of the project to ensure every member is able to complete the tasks within the given period of time. On the final week of the project submission, the team will need to show the complete program to the product owner for sprint review.

# 2. Problem Statement
 
Currently, many researches have shown that lack of physical exercise can have adverse effects of children as they grow. They will think that most of the games nowadays will greatly affect the children’s health as they do not involve physical exercises except for hand movement. However, while physical activity remains as important as ever, many studies show that arcade-style game has inherent health benefits for both children and adults. Hence, the company decided to develop an arcade-style game that is able to not only provide entertainment for the people, but improving the cognitive abilities as well as reflexes and muscle memory of the people. Aside from that, the game is able to reduce stress and depression from work or other places. It provides relaxation so that the people are able to vent their frustration via playing this arcade-style game.

# 3. initial Architecture:

Our program will follow an architecture of Model-View-Controller and the UML class diagram will have a tree structure. State machine/state pattern will be used to perform the transition between different interface. The root node of the UML class diagram is ViewManager which will hold all the reference to different interface. Switching to another interface will only require changing the current state in the ViewManager. Composite pattern is used to simplify the position setting and code maintenance of the program. All interface will be the children of the root node, while object associate with the interface will be the children of the interface. This could let the developers navigate through different classes easily. All of the UI drawing will perform in the `Draw()` function of each class. To set the position of the sprite, the current class contains the sprite could do the job by changing the argument in it. However, the parent class could change all its child position universally by setting its own argument. The field of each class will make up the model layer. All classes have `ProcessEvent()` method as this is the controller layer in the architecture. Good encapsulation will be prioritised to produce class with high cohesion and high modularity.  To conclude the initial architecture, the UML class diagram will have a tree structure and all class will have `Draw()`, `SetPosition()`, and `ProcessEvent()` method. 

# 4. Scope/initial Requirements

The goal of this project is within the next 4 – 5 weeks improve the game to make it more enjoyable, interactive, and repayable by adding; various sound effects for various events that occur in the game and well as some in-game music, implement a survival mode that increase difficulty over time to make it more challenging to the player, have a normal/casual mode for the player to relax while playing, adding a pause feature so the player can stop the game for a while and continue from where they left off, change the background and end images, and finally add any extra features if time would allow it. The project is to be completed tentatively by the 5th of December 2019.

### Use case diagram

![](https://user-images.githubusercontent.com/55528077/68868356-5be95900-0732-11ea-8720-e94a8784625d.PNG)

# 5. Cost & Time Estimation for the project

The team decided to use Azure DevOps software to perform continuous integration for the on-going project. The reason being is due to its flexibility in customizing own applications and agility that is able to manage the code flow and high quality of the programs. As the team consists of three members which including a team leader and two team members, the project does not require any cost for using the Azure DevOps as it is free for open source projects and small projects up to 5 users. The time given for the team to work on this project is four weeks. Hence, the team will work together and deliver the projects through Disciplined Agile Delivery (DAD) approach. Within this four weeks, specific requirements and features will be given by product owner to the team to implement them in the project and the team will need to ensure the completeness of the project by the end of the reviewing week.

# 6. Release Plan

In this section, the overall project schedule including the team members’ responsibilities, duration and expected release dates will be shown in the high level chart below:

![](https://user-images.githubusercontent.com/55528077/68868296-41af7b00-0732-11ea-84f6-7816da80c24a.PNG)

# 7. Risks

![](https://user-images.githubusercontent.com/55528077/68868317-4bd17980-0732-11ea-92b4-dc3b88924cc4.PNG)

# 8. other details
* Team makeup
    1. Lee Zong Yang
    2. B'Jorn Antonio George Sterling
    3. Michael Wong Geng Wu
* Budget constraints - N/A
* Communication plans:
    1. For general discussion about the project and to organize face to face meetings on Whatsapp will be used
    2. For updates about build and commits slack which has been integrated with Azure DevOps will be used 
    3. Organization of task will be done using the tools in Azure 
* Escalation procedures:
    1. The basic plan for any issue that may arise is first to notify all members of the issue and discuss the nature of the issue. After the issue is fully known and understood by all members an appropriate plan will made to resolve or counter the problem that is being experience in that particular time.
    2. If we are unable to resolve the issue ourselves then advice about the issue will be sought for from an expert (lecturer), and the next steps to be followed will be decided after seeking help.
* Governance strategy - N/A