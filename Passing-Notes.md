#####  Passing:
* Have 1-3 time step minimum time between passes.
* Shot clock, need to make decision before the time limit. Make shot clock 25 seconds (50 time steps, sets simulation limit). Make 'passing' to goal more attractive over time as shot clock winds down. Exponential (not important at start, becomes really important in final seconds)?
* Have a unique potential field for the ball.
* Move to agent/goal location with best potential. Ball can only be collocated with one of the agents but tries to move to best location.
* If incomplete pass/miss goal, end simulation. 
* Have probability of pass success as a 4th field/reward function if we have the time? Probability of successful pass from ball's location to each location on the field.
* Future research: include leading pass, lobbing pass.
* If ball hasn't been passed for X time steps then have some agents make cuts/switch locations to try and get open.
* If the vector between two attacking agents passes through a defender's zone of control, reduce the value of the other agent in the passing potential field.