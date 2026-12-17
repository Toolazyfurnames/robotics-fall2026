# Mission 1 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 10
- Reward function: 2 x alive each step + 3 x pole angle + -5 x fell
- Steps balanced: 115
- Mean cart offset: 12.8% of half-track

## Explanations

### Reward

I initially chose to only reward the model if it stayed alive and kept its angle, and while this did lead to fair results, the results greatly improved, doubled even, when I implemented a punishment of 5 points for every time it fell, which may have incentivized the model to maintain its angle for longer.

### Observation

I chose these observations because I thought it was the bare minimum the agent needed, and I didn't see the need for angle helpers, I thought that was something the agent would figure out overtime.

### Action

Frankly,  I didn't see the need for angle helpers or force bubbles. And when I tested the force bubbles they only led to worse and worse results so I didn't use any except for no force. Perhaps I needed to tweak it a little more but overall, I never got any good results from them.

### Policy_Map

The preferred push value tells us that the agent learned that pushing left keeps the pendulum up, however this also explains why every result shows the cart pushing left. The preferred state values also showed that the model may be giving up at certain points.