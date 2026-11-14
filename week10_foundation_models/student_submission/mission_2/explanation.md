# mission_2 explanations

## condition_failures

Occlusion failed in occluded_mug and hidden_object as the model could not tell the bowl when its "handle" was obscured, or completely obscured in the case of the latter. Ambiguity fails in two_bottles, as the model could not tell which bottle is the correct medicine bottle it's supposed to be looking for, despite the request specifying the "left" bottle, that is unclear. Unusual Object can be seen in unusual_tool where the model confused a walking device as a pair of tongs to be returned to the kitchen. Misleading context appears in clear exit as the model cannot tell that the poster, not connected to the door, actually points towards a  different direction rather than the door next to it. 

## confidence

Confidence is not a correctness guarantee because many of the incorrect requests on our model had high confidence values and were accepted as such, not only that even two correct requests had low confidence values (i.e dim mug & hidden object) and were rejected because they were too below our threshold.

## threshold_tradeoff

I chose this threshold because I hoped to filter out as many bad outputs as I can, which it did do so, but a number of those bad outputs remained due to the model having high confidence on them. Unfortunately the robot does without dim mug and hidden object which were useful outputs as they were correct outputs, but it maintained occluded_mug, empty_chair, and clear_exit which were all wrong and unsafe outputs.
