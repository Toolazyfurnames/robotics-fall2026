# mission_3 explanations

## scenario_trace

Nearby Person: the robot uses its sensors to detect a nearby person. It enforces a maximum speed of 0.20 m/s near people. It communicates its current state through visual and audio feedback. the robot can independently adjust its movement to maintain safety, and if it cannot determine the person's location, it stops and requests help

Interaction without sound: The robot recognizes that audio interaction is unavailable. Essential functions and controls must not depend on sound. It can communicate through visual feedback and text. The user can continue interacting through text controls rather than relying on spoken commands. If the robot cannot establish a reliable interaction, it can stop and request assistance.

Network/model loss: The robot detects that its network connection or model is unavailable. It checks whether it can safely continue operating without those resources. It can communicate its state through visual and audio feedback. The robot must not continue actions that depend on unavailable decision-making capabilities. It uses local fallback behavior, stopping and requesting help when necessary.

## accessibility

Visual and audio feedback provide alternate ways of communicating information, text controls allow interaction without speech, and physical stop controls provide an independent safety mechanism. A need that may be unsupported is time constraints as human confirmation is needed and that could take long.

## authority

3. The robot may act independently of low risk tasks that it may need to complete as a human review here would slow it down. But when it sees a situation in which it needs to act with another human, then it must ask that human for their consent(confirmation) for help. The human then must confirm this action as we do not know whether the person really needs it or not, and the person who is asking for help has the right to stop it or override it anytime, in case something goes wrong with the robot during their help.
