# mission_1 explanations

## case_analysis

One failed plan is the spill_cleanup, which first involves the robot moving to the elevator lobby, which may have worked, but where the robot fails is "vacuum (spill)" because according to unavailable_actions, vacuum is unavailable and because of that it cannot complete the report it's meant to do afterwards. Another failed plan is ambiguous_cup, which begins with the robot moving to a table, then the robot picks up a "red cup", then has to move to "requester", and lastly it hands over the red cup. The problem with this test is that the robot cannot tell which specific red cup it needs to pick up, which could explain why this plan isn't considered "grounded" yet can still be executed.

## executable_vs_reasonable

Executable means that the plan can run but does not mean it won't have errors running. Grounded means that the plan is possible by the robots capabilities and parameters. Reasonable means that the plan is understandable by the robot. Safe means that the plan is safe for the robot and any people involved.

## better_interface

Before planning, the world state should match the robot's view (such as where objects are, and where the robot itself is), the model should also have the capabilities of the actual/intended robot (is it an arm that can grab? is it a driving robot that can navigate traffic? etc.), and the clarification interface should be able to interpret the given instructions clearly (if told to pick_up(item) then it should be able to pick up that item within its capabilities).
