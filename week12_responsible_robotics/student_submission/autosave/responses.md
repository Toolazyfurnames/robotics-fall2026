# Week 12: Responsible Robotics by Design responses

- Name: Nahil Rashid
- Email: nahil.rashid41@login.cuny.edu

## final.course_reflection

This activity was more laid back and was about the safety aspects of robotics. While CS is a fun field to experiment in and do cool things with software, safety is an important part of computer science, and science in general. I think that this is an important thing to explore in order to create things that benefit society in healthy ways.

## final.synthesis

Responsible design concerns significantly influenced the architecture and behavior of the assistance robot. Instead of only focusing on efficiency alone, I designed the robot around privacy, safety, accessibility, and human authority. For privacy, the robot collects event features instead of raw video and processes sensor data locally rather than on the cloud. Event records are retained for only 13 hours, and they also contain no identifiers in logs. And Users can even request deletion of their data. But a risk that remains is that anonymized data could still reveal someone. So privacy risks linger. Safety concerns also led some restrictions on the robot's behavior. The robot is limited to a speed of 0.20 m/s near people, and it maintains a minimum personal space distance of 0.9 meters and stops when perception is uncertain. And consequential actions would require human confirmation, and an emergency stop exists for an addition safety mechanism. Accessibility was integrated through multiple communication modalities, including visual and audio feedback, text controls and physical stop controls, and will work even when one method is unavailable. Human authority is preserved by allowing the robot to perform low risk tasks while requiring human verification for requests involving humans.Users also retain the ability to stop or refuse assistance. These decisions involve trade offs. Local processing and limiting data improve privacy but limit s analysis. Human authority improves accountability but may create delays and human error, as our simulate reviewer is always right. More testing in the real world across different populations, environment and accessibility needs in necessary to establish whether the robot performs fairly and safely in practice.

## mission_1.lifecycle

An observation from collection is that the robot first collects event features over raw video evidence when it observes someone who needs assistance. The sensor data is processed locally on the robot, and no raw video is stored. The data is only retained for 13 hours, which is below the 24 hour maximum. And lastly, the user has the option to delete this evidence if they wish to.

## mission_1.necessity

The selected data is necessary for the assistance purpose because they all revolve around the balance between the robot’s actual requirements and features to operate vs the human user’s needs for privacy. I deliberately excluded video data for event features to allow the robot to at least understand its surroundings without harming the user's privacy.

## mission_1.tradeoff

The utility score is lower when we turn off certain features that give us a higher privacy risk, for example, continuous video and storing raw video. But even with those features off we get a privacy risk of 1 because we are still collecting user data and recording users, even if its not through video.

## mission_2.diagnosis

With well_lit the robot should have no confusion, with low light the problem will lie in color but the darker scene will have the confusion of ambiguity, and the mobility aid being present will bring the problem of recognizing the mobility aid. The only error we have is with darker scene 3, which has a confidence of 0.43 but is still rejected, not only that but it isn’t reviewed nor abstained and this could be pointing to a huge problem with our policy.

## mission_2.intervention

2. The causal mechanism of my selected intervention should allow for the policy to improve by alternating the sensors if one isn't doing so well, changing the threshold by itself is inefficient as there are many different tests here and changing a threshold will only affect the robots detection and even leads to some failing.

## mission_2.tradeoffs

3. With disparity, false positives, and coverage the people being assisted are the most affected physically, and they bear costs of all of these. The engineers must address these disparities and other errors. With review rates(and false positives too), we need to bear costs on the reviewer as compared to the simulated reviewer, a human reviewer can make mistakes. What we’re ultimately unsure of is whether the robot is fair across all groups of people and whether human review improves its decisions.

## mission_3.accessibility

Visual and audio feedback provide alternate ways of communicating information, text controls allow interaction without speech, and physical stop controls provide an independent safety mechanism. A need that may be unsupported is time constraints as human confirmation is needed and that could take long.

## mission_3.authority

3. The robot may act independently of low risk tasks that it may need to complete as a human review here would slow it down. But when it sees a situation in which it needs to act with another human, then it must ask that human for their consent(confirmation) for help. The human then must confirm this action as we do not know whether the person really needs it or not, and the person who is asking for help has the right to stop it or override it anytime, in case something goes wrong with the robot during their help.

## mission_3.scenario_trace

Nearby Person: the robot uses its sensors to detect a nearby person. It enforces a maximum speed of 0.20 m/s near people. It communicates its current state through visual and audio feedback. the robot can independently adjust its movement to maintain safety, and if it cannot determine the person's location, it stops and requests help

Interaction without sound: The robot recognizes that audio interaction is unavailable. Essential functions and controls must not depend on sound. It can communicate through visual feedback and text. The user can continue interacting through text controls rather than relying on spoken commands. If the robot cannot establish a reliable interaction, it can stop and request assistance.

Network/model loss: The robot detects that its network connection or model is unavailable. It checks whether it can safely continue operating without those resources. It can communicate its state through visual and audio feedback. The robot must not continue actions that depend on unavailable decision-making capabilities. It uses local fallback behavior, stopping and requesting help when necessary.
