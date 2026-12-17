# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### background_design_parts

observation = pole angle, action = nudge left, reward signal = +1 point for each ms it stays balanced

### ethical_observation_vs_reward

Yes, it should still avoid the animal due to ethical concerns but not penalizing the agent may lead it to actually hit the animal

### evaluation_replay_curve_DQN_300

### evaluation_replay_curve_Q-learning_120

The score graph and learning curve shows a trend similar to our Q-learning results so it may be following that agent.

### pendulum_state_variables

For the cart, cart position tells the notebook where the cart is and the cart velocity tells the cart how fast its moving in one direction(negative for left, positive for right). For the pole, angle tells me the angle of the pole itself, and angular velocity tells me the rate at which angle changes. When the pole starts leaning right, the number that tells you the lean is angle and the number that it is still rotating is angular velocity.

### policy_map_reading_DQN_300

### policy_map_reading_Q-learning_120

In the region where the pole angle is deep purple, the agent seems to only change state if the anglular velocity is between -1 and 1 and if angle is between 0-10. This may have to do with avoiding hitting the animal with the pole.

## Mission explanations

### mission_1

**Reward:** I initially chose to only reward the model if it stayed alive and kept its angle, and while this did lead to fair results, the results greatly improved, doubled even, when I implemented a punishment of 5 points for every time it fell, which may have incentivized the model to maintain its angle for longer.

**Observation:** I chose these observations because I thought it was the bare minimum the agent needed, and I didn't see the need for angle helpers, I thought that was something the agent would figure out overtime.

**Action:** Frankly,  I didn't see the need for angle helpers or force bubbles. And when I tested the force bubbles they only led to worse and worse results so I didn't use any except for no force. Perhaps I needed to tweak it a little more but overall, I never got any good results from them.

**Policy Map:** The preferred push value tells us that the agent learned that pushing left keeps the pendulum up, however this also explains why every result shows the cart pushing left. The preferred state values also showed that the model may be giving up at certain points.

### mission_2

**Reward:** I chose this reward function because at first I noticed that the score and steps were on a constant downward trend as instead of trying to hold the pole upright, it would just drop it. What this pointed towards was a loophole of sorts and getting to the bottom of it was the key to finding a perfect function. But realizing all the function options I had, I used abs to ensure that pole angle was only the positive value as the loophole may have been that a signed angle had taught the agent to fall on purpose. And using cos of the positive angle would convince it to hold upright as it would be highest if the pole is upright.

**Observation:** The observations were the same as last time, I think the agent should be able to operate with only the functions it needs even if it is a different learning model.

**Action:** These actions are also the same as last time, I do not see the need for any kind of push and experimenting with push only gave me worse results similar to before.

**Policy Map:** The preferred push values suggested this time that the pendulum was better balanced compared to the Q-learning agent, as it scaled hard left or right depending on angle and angular velocity, which may explain why it doesn't push towards any direction this time around. The preferred state values tell us that the agent learned to converge the state upon a specific set of angular velocities and angles to maintain the uprightness. Both of these also followed a similar downward trend.

### mission_3

**Reward:** I didn't choose this reward function, it appears empty for me.

**Observation:** These observations included the same parameters as before alongside distance to animal, which helps prevent the cart from hitting the animal but this doesn't stop the pole from hitting the animal. So that's where the angle helper comes in.

**Action:** I also added the force bubbles which may help prevent the pole from swinging too much and hitting the animal.

**Policy Map:** The preferred push value is similar to the original DQN but take a sharper dip around the positive angles, and since the animal tended to appear on the right hand side more often it was more likely to push the cart left to prevent the pole from hitting the animal. The preferred state values also show follows the similar downward trend seen in the original DQN trial but now the values are all pushed up, and this may have to do with protecting the animal.

## Final reflection

This activity was a nice look into ML and how this can be applied to robotics, which was clearly shown by the 3rd mission. I certainly want to do more in this field and I certainly am motivated too. What stood out to me about the activity was the use of different types of learning agents as I didn't even know there were more layers to this. Other than that, this was a very interesting activity to end the semester on, thank you so much for everything professor.
