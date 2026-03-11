Welcome to the CS690-Project wiki!

## Scenario: A Day in the Life of Sofia

**Morning**

Sofia wakes up, grabs her journal, and writes down a few big goals she wants to achieve: learning French, running a half marathon, and writing her first novel. She feels inspired but wonders, “How do I even start tracking my progress for these?” 

  

**Late Morning**

At work, Sofia gets distracted by back-to-back meetings and emails. She remembers her plan to spend 15 minutes learning new French words during her break but realizes she forgot to bring her vocabulary list. “I need a system to stay on track,” she thinks. 

  

**Lunch**

During lunch, Sofia talks to her mentor, who encourages her to break her big goals into smaller, manageable tasks. “Track each step and celebrate your wins,” they suggest. Sofia loves the idea but isn’t sure how to structure it across multiple goals. 

  

**Afternoon**

Later, Sofia reflects on her running progress. She remembers completing a 5K two weeks ago but doesn’t know how much further she needs to train for a half marathon. “If I could track my milestones, I’d know how close I am,” she mutters. 

  

**Evening**

At the end of the day, Sofia feels overwhelmed by her big dreams but determined to achieve them. “If I had a tool to break these down into tasks and track my progress, I’d feel more confident about reaching my goals,” she resolves. 



## Business Requirement

This progress tracking software will help Sofia to break big goals into smaller tasks, track her daily progress across multiple goals (Language learning, half marathon training, and book writing) to see how close she is to completing each goal so she can stay motivated instead of overwhelmed.

## Use Cases


* UC1: Manage Language Learning
   * FR1:  [Language learning shall consist of four types of lessons]()
   * FR2:  [The system shall create a weekly learning schedule with the four types of lessons.]()
   * FR3:  [The system shall allow the user to view their weekly learning schedule.]()
   * FR4:  [Each day the system will provide the user with their daily task(s).]()
   * FR5:  [User shall record their daily progress for the given task.]()
   * FR6:  [The user shall have the ability to view a progress report]()
  
* UC2: Manage Long Distance Training
   * FR1:  [The system shall create a 12 week progressive running schedule.]()
   * FR2:  [The system shall allow the user to view their weekly running schedule.]()
   * FR3:  [Each day the system will provide the user with their daily task(s).]()
   * FR4:  [User shall record whether or not they completed their daily task(s).]()
   * FR5:  [User shall record their tempo pace and level of endurance during their long run.]()
   * FR6:  [Each week completed shall serve as a milestone. These milestones record weekly tasks completed, miles ran (based on taskes completed) and average tempo pace and level of endurance during long run.]()
   * FR7:   [The user shall have the ability to view a progress report of their weekly milestones]()


* UC3: Manage Novel Writing Project
   * FR1:  [There shall be 5 phases. Each phase shall have one or more tasks to complete.]()
   * FR2:  [Each day the user shall record if they completed the tasks associated with each phase.]()
   * FR3:  [Completion of a phase shall be recorded as a milestone.]()
   * FR4:  [User shall have the ability to view the 5 phases of the Novel Writing process.]()
   * FR5:  [User shall have the ability to view which phases she has completed.]()

* UC4: Add a New Goal 
   * FR1:   [The user shall choose a goal amongst 3 categories]()
   * FR2:   [The user shall Input goal parameters]()
   * FR3:   [The system shall Autogenerate daily tasks or phases to complete]()

* UC5: Modify Language Learning and  Long Distance Training weekly schedule tasks
   * FR1:   [The user shall choose which goal to modify]()
   * FR2:   [The user shall Input new weekly parameters]()
   * FR3:   [The system shall autogenerate new weekly schedule and new daily tasks]()
  
## Constraints


   * The UI will be console-based.
   * Utilize dotnet latest version (10 currently)

##  Prioritization


The prioritization for each of these Use Cases and Functional relationships are as follows:

**High-priority use cases and their functional relationships**

These Functional and Non-functional relationships are essential for the running of this application. The menu and goal homepages must be set up correctly and function properly for the user to get any benefit from the software. 


   
      
       

**Medium-priority use cases and functional relationships**

After the main goal pages are established, the next step would be implementing the multi-goal dashboard, which summarizes the most important features of each goal homepage. 

   
**Low-priority use cases with their functional relationships.**

I set low priority for daily streaks and journal entries because they're considered bonus features. Sofia didn’t say she needed them, but I thought they could be an added benefit in the future for her. The Journal would allow her reflect on her progress and gain insight into her struggles. The daily streak feature would help her stay consistent with her daily language learning.

  


## Prototype

  * Goal Homepages, Goal Creation and adjustment pages:   [Prototype Drawing](https://excalidraw.com/#json=jXr44rDxYSchXwZeDx21A,iT10IXw3uclHUMk2FcLW4A)
     
       


  


