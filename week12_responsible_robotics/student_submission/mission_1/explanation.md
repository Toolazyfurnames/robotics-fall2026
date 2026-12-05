# mission_1 explanations

## necessity

The selected data is necessary for the assistance purpose because they all revolve around the balance between the robot’s actual requirements and features to operate vs the human user’s needs for privacy. I deliberately excluded video data for event features to allow the robot to at least understand its surroundings without harming the user's privacy.

## lifecycle

An observation from collection is that the robot first collects event features over raw video evidence when it observes someone who needs assistance. The sensor data is processed locally on the robot, and no raw video is stored. The data is only retained for 13 hours, which is below the 24 hour maximum. And lastly, the user has the option to delete this evidence if they wish to.

## tradeoff

The utility score is lower when we turn off certain features that give us a higher privacy risk, for example, continuous video and storing raw video. But even with those features off we get a privacy risk of 1 because we are still collecting user data and recording users, even if its not through video.
