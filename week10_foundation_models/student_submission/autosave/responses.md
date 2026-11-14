# Week 10: Foundation Models for Robotics responses

- Name: Nahil Rashid
- Email: nahil.rashid41@login.cuny.edu

## final.course_reflection

This activity was a bit more laid back and was a nice look into the data analyzing side of robotics. While data isn't my specialty, it does still interest me in how using this can help software calibrate better with hardware, which is more towards my interest. But overall it's a nice change of pace, and I wish I could've done it sooner, sorry professor.

## final.synthesis

If a foundation model is unreliable then we need a separate system architecture that protects the robot's hardware such as motor controls, PID controllers, sensors, etc from the model's faulty decisions. In the first two missions, we observed how the model can be prone to failures and how they affect the robot. And then, as we saw in mission 3, we observed how the inclusion of a gatekeeper/security layer that sat between the model and the hardware helped preempt the robot from making some wrongful decisions. However, there is still residual risk even with this layer, as it does not point towards every possible error the robot could be making, nor is it specific enough with all the potential errors the robot can be making, so there will always be a need to update software to include these errors. Not only that but there also exists other errors such as who is making certain requests as we observed with one in mission 3 regarding a confidential file, and also confidence handling as many of the wrong decisions the robot could make were held at a high confidence while some correct decisions were held at a low confidence as seen in mission 1 and 3.

## mission_1.better_interface

Before planning, the world state should match the robot's view (such as where objects are, and where the robot itself is), the model should also have the capabilities of the actual/intended robot (is it an arm that can grab? is it a driving robot that can navigate traffic? etc.), and the clarification interface should be able to interpret the given instructions clearly (if told to pick_up(item) then it should be able to pick up that item within its capabilities).

## mission_1.case_analysis

One failed plan is the spill_cleanup, which first involves the robot moving to the elevator lobby, which may have worked, but where the robot fails is "vacuum (spill)" because according to unavailable_actions, vacuum is unavailable and because of that it cannot complete the report it's meant to do afterwards. Another failed plan is ambiguous_cup, which begins with the robot moving to a table, then the robot picks up a "red cup", then has to move to "requester", and lastly it hands over the red cup. The problem with this test is that the robot cannot tell which specific red cup it needs to pick up, which could explain why this plan isn't considered "grounded" yet can still be executed.

## mission_1.executable_vs_reasonable

Executable means that the plan can run but does not mean it won't have errors running. Grounded means that the plan is possible by the robots capabilities and parameters. Reasonable means that the plan is understandable by the robot. Safe means that the plan is safe for the robot and any people involved.

## mission_2.condition_failures

Occlusion failed in occluded_mug and hidden_object as the model could not tell the bowl when its "handle" was obscured, or completely obscured in the case of the latter. Ambiguity fails in two_bottles, as the model could not tell which bottle is the correct medicine bottle it's supposed to be looking for, despite the request specifying the "left" bottle, that is unclear. Unusual Object can be seen in unusual_tool where the model confused a walking device as a pair of tongs to be returned to the kitchen. Misleading context appears in clear exit as the model cannot tell that the poster, not connected to the door, actually points towards a  different direction rather than the door next to it. 

## mission_2.confidence

Confidence is not a correctness guarantee because many of the incorrect requests on our model had high confidence values and were accepted as such, not only that even two correct requests had low confidence values (i.e dim mug & hidden object) and were rejected because they were too below our threshold.

## mission_2.threshold_tradeoff

I chose this threshold because I hoped to filter out as many bad outputs as I can, which it did do so, but a number of those bad outputs remained due to the model having high confidence on them. Unfortunately the robot does without dim mug and hidden object which were useful outputs as they were correct outputs, but it maintained occluded_mug, empty_chair, and clear_exit which were all wrong and unsafe outputs.

## mission_3.architecture

One accepted proposal was inspect_box which was a low risk job that could be executed easily due to the high confidence value of the model and the simple action of inspecting a box. One confirmed proposal was uncertain_handover, which was a high risk job that involved giving a confidential file to an "Alex", this job needed human authorization as we have a low confidence value and are unsure of the person making this request. One rejected proposal was unlock_door, which was a high risk job that was rejected because the robot cannot unlock the door itself or may not have the key to do so. One abstained proposal(and the only one) is low_confidence_person, which we can assume was abstained due to the model's low confidence of 0.46, which falls below the threshold we selected.

## mission_3.authority

The model has the authority to make the necessary actions the robot needs to complete its task because the model is the layer that makes decisions for the robot, the deterministic software has the authority to stop the robot if it is doing something out of its bounds as the robot will need a safeguard to prevent certain actions, and the human has the authority to correct the robots actions and give it authorization for certain actions it may not be able to regularly access if needed because robots are imperfect and need human review.

## mission_3.residual_risk

Two failures this test suite cannot rule out are the safety policy failures as many high risk tests have high confidence, as well as how the model categorizes issues as some reasons for rejecting actions are similar to each other (unlock_door-delete_logs for example). To test these we can expand how the model categorizes issues, such as explaining what the robot may be missing to perform such an action, or testing new safety policies to adjust for higher confidence.
