# Mission 2 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 2 x alive each step + 1 x pole angle + 1 x pole angle + -1 x cart position + -5 x fell
- Steps balanced: 277
- Mean cart offset: 18.9% of half-track

## Explanations

### Reward

I chose this reward function because at first I noticed that the score and steps were on a constant downward trend as instead of trying to hold the pole upright, it would just drop it. What this pointed towards was a loophole of sorts and getting to the bottom of it was the key to finding a perfect function. But realizing all the function options I had, I used abs to ensure that pole angle was only the positive value as the loophole may have been that a signed angle had taught the agent to fall on purpose. And using cos of the positive angle would convince it to hold upright as it would be highest if the pole is upright.

### Observation

The observations were the same as last time, I think the agent should be able to operate with only the functions it needs even if it is a different learning model.

### Action

These actions are also the same as last time, I do not see the need for any kind of push and experimenting with push only gave me worse results similar to before.

### Policy_Map

The preferred push values suggested this time that the pendulum was better balanced compared to the Q-learning agent, as it scaled hard left or right depending on angle and angular velocity, which may explain why it doesn't push towards any direction this time around. The preferred state values tell us that the agent learned to converge the state upon a specific set of angular velocities and angles to maintain the uprightness. Both of these also followed a similar downward trend.