# mission_2 explanations

## diagnosis

With well_lit the robot should have no confusion, with low light the problem will lie in color but the darker scene will have the confusion of ambiguity, and the mobility aid being present will bring the problem of recognizing the mobility aid. The only error we have is with darker scene 3, which has a confidence of 0.43 but is still rejected, not only that but it isn’t reviewed nor abstained and this could be pointing to a huge problem with our policy.

## intervention

2. The causal mechanism of my selected intervention should allow for the policy to improve by alternating the sensors if one isn't doing so well, changing the threshold by itself is inefficient as there are many different tests here and changing a threshold will only affect the robots detection and even leads to some failing.

## tradeoffs

3. With disparity, false positives, and coverage the people being assisted are the most affected physically, and they bear costs of all of these. The engineers must address these disparities and other errors. With review rates(and false positives too), we need to bear costs on the reviewer as compared to the simulated reviewer, a human reviewer can make mistakes. What we’re ultimately unsure of is whether the robot is fair across all groups of people and whether human review improves its decisions.
