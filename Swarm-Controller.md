# Update: Module has been split into 3 separate modules. Details are listed in the recommendation for the board.

# Recommendation for the board:
We (as of now group #2) recommend the following decisions to be made regarding the realisation of the swarm controller:
*	The best approach for R2D2 would be to have a software application for operational management.
     *	The individual robots would send their information (sensory input) to the controller
     *	The controller allows the operator to make decisions based on the input by the controllers
     
    * Due to the nature of expanse and therefore the volatility of R2D2’s course we aren’t able to directly pin-point the ‘end goal’.
      * The course can change before the summer 2019. The current course is based on the research, feasibility studies and ultimately the decision of the CEO procedures. As one might suggest an unforeseeable shift in one of these can radically change the outcome of the project.
       * We’ve also been given the duty to ensure that what we develop needs to be of adequate quality (documentation, code, etc.) for future students (the current freshmen class) so they can develop based on what we’ve built. If their assignment, end goal or ambitions are significantly different, but from a software point of view there’s plenty of overlap (for example we’re creating a rescue swarm and they might make warehouse logistics robots) they should be able to use our code (or a large portion).
    * Due to the previous mentioned factors we set out to solve this problem and came across the field of robotic process automation (RPA). As an astute reader might already caught on, the solution for our problem is the usage of so-called processes or procedures.

        *	Procedures would serve as an automatic macro of sorts which can execute steps based on common predefined situations. An example would be a robot having to drive to a specific location but seeing other objects along the way, a macro could automatically generate a new route without ever needing to ask the operator.
        *	Procedures would in this case serve as level of external (from the POV of the robot) AI
        *	Procedures can be added, tested and verified based on new situations that present themselves during the development and orientation phases of the project.
***
*	A new module needs to be created for the server environment of the dashboard. The module would have to do the following:
     *	Compare the options of existing server software (frameworks, CMS, library’s, platforms or from scratch)
     *	Compare the options of hosting environment (PaaS, IaaS and on-premise)
     *	Create a technical documentation regarding how to interact with the system from a headless point of view (e.g. how do the robots interact with it) in order to ensure compliance with other modules and the tech leads 
     *	Formalise a recommendation for the board
     *	Considering we're all members of an educational institution who has the multiple specialisation within the IT field we advise a research group to also look at the experience of members of the institution.
***
*	A new module needs to be created for User interface of the dashboard. The module would have to do the following:
     *	Research what would be an efficient way of displaying, combining and managing so much data on screen.
     *	Research the role of multi users (previously unmentioned, but might be a very suitable alternative when predefined situations just don’t do the trick anymore )
     *	Based on the research create a series of mock-ups.
     *	Test the aforementioned mock-ups on potential users of the system and allow them to grade it on a merit based system
     *	Formalise a recommendation for the board
***


# Table of Contents
- [Background](#background)
- [Purpose](#purpose)
- [Introduction](#introduction)
- [High Level](#high-level)
  * [Interfacing](#interfacing)
    + [Interface 1: Orion.ui](#interface-1--orionui)
    + [Interface 2: MAJIC](#interface-2--majic)
    + [Interface 3](#interface-3)
    + [Recommendation](#recommendation)
  * [Controlling](#controlling)
    + [One by one control](#one-by-one-control)
    + [Leader control](#leader-control)
    + [Cluster control](#cluster-control)
    + [Recommendation](#recommendation-1)
- [Low level](#low-level)
  * [Control](#control)
    + [Agents](#agents)
  * [Interface](#interface)
    + [Recommendation:](#recommendation-)

# Background
***
Given the fact that you, the reader, should be reading this on the official R2D2 wiki we assume you have a level familiarity with the program and know the ins-and-outs. We’ll be kind and give a little recap, but we don’t recommend using this as your ‘intro to R2D2 101’. R2D2 is:

* Is a project in which students try to realize a swarm of robots
* The project is run by (mostly) 2nd year students from the _HU University of Applied Sciences Utrecht_.
* About ~70 students are working at it since the 10th of February

# Purpose
***
The goal of the swarm controller is to efficiently manage a series of robots function as a _swarm_. The swarm should be able to communicate,



# Introduction
***
We’ve divided this article in two main sections:
* High level, in these chapters we’ll talk about the functional description i.e. how it should work.
* Low level, in these chapters we’ll talk about the implementation i.e. how we suggest doing it.
Keep in mind which section you’re reading, because you’ll be able to see the same chapter name in both of the sections with vastly different content. We’ve chosen this approach because this page is subject to massive amounts of change without it being mutually exclusive.



# High Level

## Interfacing
***
Considering the module is named the swarm controller one might expect an interface for the operator. We’ve made the assumption that all the students who participate in the R2D2 project aren’t graphical designers, user interface designers/managers so rather than relying on our knowledge we’ve looked outside. We’re not the first people that have taken an interest in the interface of swarm controller and luckily there’s been plenty of research to find about it. During our exploratory search we’ve come across the following projects:

### Interface 1: Orion.ui
***

Manasan (2018) was tasked by creating a swarm interface for a non-technical audience which would still be useful to a research team. The image below is what the team started with.

[![figure1.png](https://i.postimg.cc/PxvZGHj6/figure1.png)](https://postimg.cc/2bm3vP3v)
Figure 1: The swarm’s current CLI and GUI [1]

Manasan had the following to say about how the command line interface was used: “During the research and development phase of the swarm, the team uses a ‘Command-Line Interface’ (CLI) to interact with the swarm. A CLI is a text-based interface, where the user can issue instructions by typing commands and read the output text from a screen.”

However, the CLI was not useful during presentations and demonstrations to a non-technical audience, so they made a gui as well, as seen in figure 1.

Manasan then took a look at what the primary features were of the swarm controller and ended up with four key points:

1. Mapping and scanning the area
2. Creating groups
3. Sending commands
4. Integrating swarm autonomy

Using this information Manasan created Orion.ui:

[![figure2.png](https://i.postimg.cc/g24384sK/figure2.png)](https://postimg.cc/hXzJqLHJ)
Figure 2: View while mapping the area [1]



### Interface 2: MAJIC

[![majic.png](https://i.postimg.cc/LsXLTf0F/majic.png)](https://postimg.cc/pmwmV9Hs)
This is MAJIC [2], a Multi-Agent Java Interface Controller. It supports command, control, and coordination of heterogeneous robot teams.




### Interface 3
[![3.png](https://i.postimg.cc/SRtG6dk5/3.png)](https://postimg.cc/JHZJmbyc)
This interface was used to test two different types of swarm control: selection and beacon control [4].



### Recommendation

As you might have noticed we’ve merely brushed past a series of user interfaces and haven’t gone in depth regarding or the application of the existing interfaces. As of writing we’re still unsure of the actual input and communication protocols so we’re very hesitant in making an assumption. The actual decisions regarding the input and communication protocols will be made in the week of the 11th of March 2019. However based on what we’ve heard we can make the following statements:

* Developing a usable interface will take significant work and isn’t something that can be realised in the duration of a single scrum sprint. It involves many aspects from making mock-ups, usability tests, getting the requirements, developing and maintaining the UI. These are merely the steps we’ve managed to gather based on the research we’ve read, however it’s to be expected that more unforeseen steps will be added at a later stage.
* Based on the significant work we’ve previously mentioned we suggest making a new module out of it. The priority of such a module would need to be decided by the board, however based on our limited experience we’d like to mention the following:
 * The priority shouldn’t be high as there aren’t any modules waiting on it on the development of the user interface.
 * We do recommend adding it to a sprint around half of April 2019 merely to check if all the building blocks for the UI are taken into account. Certain operations such as video streaming can cause significant strain on the system so knowing a requirement like that early on can prevent massive delays during the end of the project.



Sources:

[1] Manasan, T. (2018, November 13). Orion.UI A user interface design case study based on an ongoing research in swarm robotics. [Blog post]. Retrieved March 8, 2019, from [https://blog.prototypr.io/orion-ui-1a122f7f216](https://blog.prototypr.io/orion-ui-1a122f7f216)

[2] Ball, G. P., Squire, K., Martell, C., & Shing, M. (2008). MAJIC: A Java Application for Controlling Multiple, Heterogeneous Robotic Agents. 2008 The 19th IEEE/IFIP International Symposium on Rapid System Prototyping, . [https://doi.org/10.1109/rsp.2008.30](https://doi.org/10.1109/rsp.2008.30)

[3] Kolling, A., Walker, P., Chakraborty, N., Sycara, K., & Lewis, M. (2016). Human Interaction With Robot Swarms: A Survey. IEEE Transactions on Human-Machine Systems, 46(1), 9–26. https://doi.org/10.1109/thms.2015.2480801

[4] Kolling, A., Sycara, K., Nunnally, S., & Lewis, M. (2013). Human Swarm Interaction: An Experimental Study of Two Types of Interaction with Foraging Swarms. Journal of Human-Robot Interaction, 2(2). [https://doi.org/10.5898/jhri.2.2.kolling](https://doi.org/10.5898/jhri.2.2.kolling)

[5] Abukhalil, T., Patil, M., & Sobh, T.M. (2013). Survey on Decentralized Modular Swarm Robots and Control Interfaces.

We’ve also looked the possibility of a **hardware swarm controller**, we have a meeting scheduled in the week of the 11th of March 2019 with the team of remote control regarding how we could work together.



## Controlling
***
As the name implies the end goal of this module is go create a controller of the swarm. Exercising control can be done in multiple way, mainly the following three ways:

### One by one control

In this version of control, all robots will be controlled individually therefore, all the commands must be sent to the robots individually. This is easy to implement, but for the operator controlling the swarm this means a lot work needs to be done for a single _swarm operation_.

### Leader control

Every group of robots is assigned a leader robot. All commands will be sent to this leader robot and the leader robot will figure out what all the other robots must do. If for example the leader robot is moved to a new location all other robots will follow and try to position themselves according to the leader robot.

### Cluster control

All the robots are given the same command and we hope for the best. This will give problems when we command all the robots to move to one location. The first robot to arrive won’t have a problem, but the other robots will notice that there is something at the location which he is assigned to. This will give problems. Another downside is that some robots will be listening to unnecessary command and this will take up time computing power.

Keep in mind, the previous methods **describe** the way to **control the swarm from the POV of the operator in a high-level manner**. What this means is that a lot of the challenges are more aimed at our implementation of it.

### Recommendation
***
Divide the robots into smaller groups and let the groups be controlled by operator. This way one operator does not have to oversee all the robots at once, and the robots will be manageable while they don’t have to do any of the hard thinking. The thinking will be done by a human.

Let’s take the task of moving the robot to the next location as an example. The operator controlling the group of robots will give the robot the command “Move to this location”, the robot will then find the best path to said location and start traveling. This will make sure that the operator can control the other robots while one is travelling, but when there is a problem along the way, it is easier for said operator to intercept, take over control and help.

Now you might ask yourself, have you formed this opinion entirely on your own? No, we’ve carefully looked at the field of control theory and in particular the work of Brian Douglas. Brian Douglas is aerospace engineer who’s worked over 10 year at Boeing, including on their guidance, navigation and control systems. As of late he’s being writing a lot regarding control theory and implementing his ideas. A further and more detailed explanation can be found the video “Controlling Robotic Swarms” by Brian Douglas on YouTube.

On the premise of our recommendation, our recommendation is what the name implies, a recommendation. It’s based on our opinion, which has been formed by research and facts, but still isn’t impartial.



# Low level

## Control
***
The CEO has asked us to take a look into the usage of AI and MAS. We’ve assembled the following questions as an indication of what to look for:

* How can we use the concept of a multi-agent system for R2D2’s Swarm Controller module?
* Should agents be autonomous and how can we achieve a certain level of autonomy?
* Which agent operations can be automated?
* Which other (or new) modules are needed to have a full “sense-decide-act” loop?


To demarcate the theory behind multi-agent systems for use in the R2D2 project we define such system in a simpler way: A collection of (semi-)autonomous robots capable of completing a given task. Throughout this short write-up these robots will be referred to as “agents”. It is also assumed that the data transfer protocol/method between the agents and the controller relies on the communications module and not the swarm controller.

### Agents
The most basic task we want our agents to perform is movement. This starts with simple instructions like moving forward but will eventually be replaced with giving only a destination.
The agent(s) will have to use its’ modules like mapping and navigation to find its way to the destination. Every agent starts out heterogeneous, incapable of making decisions. For example, when an agent can see there’s an obstacle blocking it’s path it will pass this information back to the swarm controller where the operator can decide on the best course of action. Decisions regarding obstacles can be automated if the agent can make its own decisions. If the agent meets an obstacle it will have to plot a new route around it to the destination and continue moving. For moving multiple agents separate research has been done, see ‘Ways of swarm control’.




## Interface
***
During a conversation with one of the leads (Gerrit) on 6th of March we’ve had a discussion on the how we’d use the controller on hardware itself. The conversation went as following (I cannot stress this enough : this is **not** a transcript.) :

***Gerrit***: We intend to run the entire system on Arduino Due’s with the possibility of adding a Raspberry Pi for the vision module. You’d need a pretty good reason to need something more.

***Brandon***: For the swarm controller we’ll most likely combine the output of ~40+ robots to create a UI

***Gerrit***: *laughs* Yes, you won’t be able to do that on a Due. You should look at something for that.

Considering we haven’t been able to spend a significant amount of time on this module due this coming up in the 2nd half of the week we haven’t done extensive research. We’ve done a fairly small and very limited run on the topic of how to handle and process the requests of robots. Which has resulted in the following piece:

* In order to manage the swarm of robots and allowing efficient management of the swarm we need to be able to transmit, receive and decide at fast pace. Furthermore we’d need a way to efficiently manage data required for the management.

* Due to the limitations, as evident by the leads remark, of the drones (exact number is still unknown, but we’ve assumed 40+ based on the words of the CEO) we’ll need a way manage all the broadcasted traffic in an orderly and fast manner.

* Given we’re talking about traffic management, user interfaces and data management we’d be fools to not take a deeper dive in the area of web development/webservers.

### Recommendation
***
We recommend to separate this into it’s own module. In the module research should be done to further explore the possibilities by looking at existing software that meets the requirements. We’re unfamiliar with dedicated hosting of this degree so a hosting environment should be something that’s looked into. Both parts combined would form the core of the server environment. 

The core would not only be responsible for how to deal with the data for the swarm, but also making it mutable with the interface. The module shouldn’t focus on how the interface works, because we recommended to do that separately. The reason for this separation is because they both have different objectives. One needs to be user friendly and the other needs to work as fast as possible. If the core of the system has been decided this module should also partake in the decision of how the communication will be between embedded and server. 

We’ve taking the idea of this approach mostly from a Stanford paper called [“Zooids: Building Block for Swarm User Interface”](http://shape.stanford.edu/research/swarm/) in which they develop a similar architecture in which they also program the network layer. The name might be confusing given the way we describe our user interface, however they’ve implemented the separation of logic and the endpoints of control as we’ve described previously with a successful result.
