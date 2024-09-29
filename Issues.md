# Issues

This page will overview the current issues with GPTPet potentially requiring a new iteration of GPTPet.

## Issue 1: Getting stuck from relying on text descriptions. 

Consider this section of logs. GPTPet's goal at the moment is to "find the fridge since I was called to it." As you can see, at each step GPTPet seemed to make reasonable tasks to complete this goal at each step(Labeled Task 0-4). These steps include going down passageways that lead to the the kitchen, turning to find more passageways, and going to a trash can to find more routes. 

The issues becomes apparent in Figure 1. This diagram shows the path GPTPet takes following these tasks. As you can see rather than moving to the fridge, GPTPet has turned itself into a corner between Tasks 3 & 4. This is a common theme, logical actions following text descriptions of your surroundings, leading to GPTPet getting stuck until it happens to turn enough to find a new passageway leading to something more interesting. 

```yaml
current_goal: find the fridge since I was called to it
time: 2024-09-28 19:13:15.725086
list_of_previous_tasks_newest_to_oldest:
  - executor_output: 'Something went wrong. Got following exception when running on
      robot: passageway `kitchen_passageway` is too close cannot move through it.'
    reasoning: I am currently in the kitchen area and there is a passageway named kitchen_passageway
      that leads to another part of the kitchen. Since my goal is to find the fridge
      and I haven't fully explored this area yet, I should go down the kitchen_passageway.
    task: Go to kitchen_passageway (Task 0)
    task_succeeded: false
  - reasoning: I am currently in the kitchen area and there is a passageway named kitchen_passageway
      that leads to another part of the kitchen. Since my goal is to find the fridge
      and I haven't fully explored this area yet, I should go down the kitchen_passageway.
    task: Go to kitchen_passageway (Task 1)
    task_succeeded: true
  - reasoning: My human just commanded me to go to the kitchen. Since I am currently
      facing a tiled wall and there are no passageways or objects in view, I should
      turn to find the kitchen.
    task: Turn 90 degrees right (Task 2)
    task_succeeded: true
  - reasoning: I have already explored the kitchen_passageway, and I am currently close
      to the silver_trash_can. To continue exploring my environment, I should move towards
      the silver_trash_can to see if there is anything interesting around it.
    task: Go to silver_trash_can (Task 3)
    task_succeeded: true
  - reasoning: I want to explore the kitchen_passageway since it leads to another part
      of the kitchen and I haven't fully explored this area yet.
    task: Go to kitchen_passageway (Task 4)
    task_succeeded: true
```

<img width="726" alt="image" src="https://github.com/user-attachments/assets/797d379e-0b2f-4665-a559-7983ae99057c">

Figure 1: Path of GPTPet.
