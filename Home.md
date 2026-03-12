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
   * FR1:  [Language learning shall consist of four types of lessons](https://github.com/Ayana-Gray/CS690-Project/issues/1)
   * FR2:  [The system shall create a weekly learning schedule with the four types of lessons.](https://github.com/Ayana-Gray/CS690-Project/issues/2)
   * FR3:  [The system shall allow the user to view their weekly learning schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/3)
   * FR4:  [Each day the system will provide the user with their daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/4)
   * FR5:  [User shall record their daily progress for the given task.](https://github.com/Ayana-Gray/CS690-Project/issues/5)
   * FR6:  [The user shall have the ability to view a progress report](https://github.com/Ayana-Gray/CS690-Project/issues/6)
   * FR7: [The system shall allow the user to set a reminder in the language learning daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/7)
   * NFR1: [Usability - How easily users accomplish tasks.](https://github.com/Ayana-Gray/CS690-Project/issues/8)
  
* UC2: Manage Long Distance Training
   * FR1:  [The system shall create a 16 week progressive running schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/9)
   * FR2:  [The system shall allow the user to view their weekly running schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/10)
   * FR3:  [Each day the system will provide the user with their daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/11)
   * FR4:  [User shall record their progress.](https://github.com/Ayana-Gray/CS690-Project/issues/12)
   * FR5:  [The system shall tabulate weekly milestones based on tasks completed, miles ran, long run tempo pace and perceived endurance.]()
   * FR6:  [The user shall have the ability to view a progress report of their weekly milestones.]()
   * NFR1: [Usability - How easily users accomplish tasks.](https://github.com/Ayana-Gray/CS690-Project/issues/)


* UC3: Manage Novel Writing Project
   * FR1:  [There shall be 5 phases. Each phase shall have one or more tasks to complete.]()
   * FR2:  [Each day the user shall record if they completed the tasks associated with each phase.]()
   * FR3:  [Completion of a phase shall be recorded as a milestone.]()
   * FR4:  [User shall have the ability to view the 5 phases of the Novel Writing process.]()
   * FR5:  [User shall have the ability to view which phases she has completed.]()
   * NFR1: [Usability - How easily users accomplish tasks.](https://github.com/Ayana-Gray/CS690-Project/issues/)


* UC4: Reset Language Learning, Long Distance Training, and Novel Writing Project.
   * FR1:   [User can reset the Language Learning Module once her lessons are complete.](https://github.com/Ayana-Gray/CS690-Project/wiki/Home/_edit)
   * FR2:   [User can reset her Long Distance Training Module once her race is completed.](https://github.com/Ayana-Gray/CS690-Project/wiki/Home/_edit)
   * FR3:   [User can reset the Novel Writing Project once the project is completed.](https://github.com/Ayana-Gray/CS690-Project/wiki/Home/_edit)


* UC5: Add a Journal Entry 
   * FR1:   [The user shall record a Journal entry]()
   * FR2:   [The user shall be able to view old Journal entries.]()
  

  
## Constraints


   * The UI will be console-based.
   * Utilize dotnet latest version (10 currently)

##  Prioritization


The prioritization for each of these Use Cases and Functional relationships are as follows:

**High-priority use cases and their functional relationships**

The Functional and Non-functional relationships are essential for the running of this application. The goal homepages must function properly for the user to get any benefit from the app. 

  * UC1 FR1:  [Language learning shall consist of four types of lessons](https://github.com/Ayana-Gray/CS690-Project/issues/1)
   * UC1 FR2:  [The system shall create a weekly learning schedule with the four types of lessons.](https://github.com/Ayana-Gray/CS690-Project/issues/2)
   * UC1 FR3:  [The system shall allow the user to view their weekly learning schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/3)
   * UC1 FR4:  [Each day the system will provide the user with their daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/4)
   * UC1 FR5:  [User shall record their daily progress for the given task.](https://github.com/Ayana-Gray/CS690-Project/issues/5)
   * UC1 FR6:  [The user shall have the ability to view a progress report](https://github.com/Ayana-Gray/CS690-Project/issues/6)
   * UC1 FR7: [The system shall allow the user to set a reminder in the language learning daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/7)
   * UC1 NFR1: [Usability- How easily users accomplish tasks.](https://github.com/Ayana-Gray/CS690-Project/issues/8)
   * UC2 FR1:  [The system shall create a 16 week progressive running schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/9)
   * UC2 FR2:  [The system shall allow the user to view their weekly running schedule.](https://github.com/Ayana-Gray/CS690-Project/issues/10)
   * UC2 FR3:  [Each day the system will provide the user with their daily task(s).](https://github.com/Ayana-Gray/CS690-Project/issues/11)
   * UC2 FR4:  [User shall record their progress.](https://github.com/Ayana-Gray/CS690-Project/issues/12)

   
      
       

**Medium-priority use cases and functional relationships**

After the main goal pages are established, the next step would be implementing the Add a New Goal. 

   
**Low-priority use cases with their functional relationships.**

I set low priority for journal entries and reset goals because they're considered bonus features. Sofia didn’t say she needed them, but I thought they could be an added benefit in the future for her. The Journal would allow her reflect on her progress and gain insight into her struggles. The reset goal feature would keep her similar future goals organized and on track.

   * UC3 FR6: [User shall have the ability to reset the project back to zero once the novel writing project is completed.](https://github.com/Ayana-Gray/CS690-Project/wiki/Home/_edit)
   * UC5 FR1:   [The user shall record a Journal entry]()
   * UC5 FR2:   [The user shall be able to view old Journal entries.]()
  


## Prototype

  * Goal Homepages, Goal Creation and adjustment pages:   [Prototype Drawing](https://excalidraw.com/#json=jXr44rDxYSchXwZeDx21A,iT10IXw3uclHUMk2FcLW4A)
     
       


  


