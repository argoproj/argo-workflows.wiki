The Argo UI has been instrumental in helping users monitor the workflows and debug the workflow issues. In the 2.1 release, we are adding DAG visualization in the UI. 

![](https://github.com/argoproj/argo/blob/master/assets/Argo_UI_2.1.gif?raw=true)


## Timeline view of DAG execution and events

Timeline based display of workflows and events have been a part of the UI since the early versions of Argo. In the 2.1 release, the Argo UI displays DAG steps and critical events in a timeline to help the users to analyze and debug.

Each bar on the timeline represents a step in the DAG, it's status and it’s execution time. For the selected step, UI also displays dependencies on the timeline and right side panel displays summary, containers (main container and sidecars) and artifacts. The event badges allow user to quickly navigate to the steps with errors.


## DAG Dependency view

Dependency view displays the step relationships, step status, used containers and artifacts for the selected step.