# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Right to Left

As English speakers we tend to evaluate everything as left to right; solving a mathematical problem, looking at art work, choosing which fork in the road to take, is all based on the direction we read in.

So you might assume animations graphs are evaluated left to right. They are not. The `Output Pose` is the first node to evaluate on an anim graph. The logic that runs in each animation node specifically tells the connected pose to evaluate itself, which continues up the chain.

However, most animation nodes will tell their connected pose to evaluate and then perform their own logic. This can get confusing. Because the result is that our _pose_ does result in a left-to-right evaluation. But then the functionality of each node occurring post-pose-evaluation evaluates right-to-left

What if we bind update functions to these nodes? If we have 3 nodes, NodeA/NodeB/NodeC, connected in that order with NodeA on the right and NodeC on the left, if NodeB needs data that is evaluated by a different node and you put it on NodeA, the resulting data will be a frame behind! It would actually be correct to evaluate this data in NodeC.

***
### WORK IN PROGRESS