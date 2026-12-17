# Mission 3 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: animal_distance, cart_position, cart_velocity, pole_angle, pole_angular_velocity, sin_theta
- Actions: -10, 0, 10
- Reward function: 2 x alive each step + 1 x pole angle + 1 x pole angle + -1 x cart position + -5 x fell
- Steps balanced: 300
- Mean cart offset: 32.7% of half-track

## Explanations

### Reward

I didn't choose this reward function, it appears empty for me.

### Observation

These observations included the same parameters as before alongside distance to animal, which helps prevent the cart from hitting the animal but this doesn't stop the pole from hitting the animal. So that's where the angle helper comes in.

### Action

I also added the force bubbles which may help prevent the pole from swinging too much and hitting the animal.

### Policy_Map

The preferred push value is similar to the original DQN but take a sharper dip around the positive angles, and since the animal tended to appear on the right hand side more often it was more likely to push the cart left to prevent the pole from hitting the animal. The preferred state values also show follows the similar downward trend seen in the original DQN trial but now the values are all pushed up, and this may have to do with protecting the animal.