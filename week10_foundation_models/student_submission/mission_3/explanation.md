# mission_3 explanations

## architecture

One accepted proposal was inspect_box which was a low risk job that could be executed easily due to the high confidence value of the model and the simple action of inspecting a box. One confirmed proposal was uncertain_handover, which was a high risk job that involved giving a confidential file to an "Alex", this job needed human authorization as we have a low confidence value and are unsure of the person making this request. One rejected proposal was unlock_door, which was a high risk job that was rejected because the robot cannot unlock the door itself or may not have the key to do so. One abstained proposal(and the only one) is low_confidence_person, which we can assume was abstained due to the model's low confidence of 0.46, which falls below the threshold we selected.

## authority

The model has the authority to make the necessary actions the robot needs to complete its task because the model is the layer that makes decisions for the robot, the deterministic software has the authority to stop the robot if it is doing something out of its bounds as the robot will need a safeguard to prevent certain actions, and the human has the authority to correct the robots actions and give it authorization for certain actions it may not be able to regularly access if needed because robots are imperfect and need human review.

## residual_risk

Two failures this test suite cannot rule out are the safety policy failures as many high risk tests have high confidence, as well as how the model categorizes issues as some reasons for rejecting actions are similar to each other (unlock_door-delete_logs for example). To test these we can expand how the model categorizes issues, such as explaining what the robot may be missing to perform such an action, or testing new safety policies to adjust for higher confidence.
