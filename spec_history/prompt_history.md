MCEN 1030 — Final Project

This document indexes earlier project conversations and records how the project specifications evolved throughout development. Quoted prompts are original user messages. Other entries summarize previous discussions.

November 3, 2026 — Initial Project Ideas

Original prompt:

“Make it more fun since we can base it on literally anything we want, maybe make it about sports”

Development decision:

We decided to pursue a basketball shot optimization project that applied computational engineering methods to a real-world sports problem.

November 5, 2026 — Background Research

Original prompt:

“Based on the shot optimization project, can you find me some papers based on the nature behind thje baskjetball shot and what optimizes it the most”

Development decision:

We began investigating the physical variables that influence basketball shooting success, including release angle, velocity, height, distance, and spin.

The initial project proposal included both a physics simulator and an analysis of real basketball statistics.

November 10, 2026 — Major Specification Change

Original prompt:

“does this code rely on statisctic or not because we have pivoted the project to souley be a simulation based on our own testing and guess and check rather than actual nba data, we want to focus on mainly shot angle, speed, and height with the inclusion of probability of consistency”

Additional original prompt:

“we will be focusing soley on free throws to keep the variability at a minimum”

Specification changes:

Removed the NBA statistical analysis component.

Restricted the simulation to basketball free throws.

Focused on release angle, release speed, and release height.

Incorporated shooting consistency and human error.

Used computationally generated data instead of external player statistics.

Reason for change:

Restricting the project to free throws reduced the number of uncontrolled variables and allowed us to focus on the relationship between projectile motion and shooting probability.

November 17, 2026 — Simulation Development

Summary of previous discussion:

The project was refined to focus entirely on a functioning basketball free throw simulator. Existing code errors needed to be resolved, and the physics model needed to operate independently of external datasets.

The code was to include understandable explanations of each major computational step rather than excessive line-by-line comments.

November 19, 2026 — Interactive Simulator

Original prompt:

“instead of having to go through the code to chnage the values, can you make it so that there is a slider at the top that can allow you to change each variable while still taking into account the variabiloity of each value due to human error”

Specification changes:

Added interactive controls for release angle, speed, and height.

Added adjustable human-error parameters.

Allowed users to investigate different shooting conditions without manually editing the code.

Integrated the interactive simulator with the projectile motion model.

Reason for change:

Interactive controls made the program easier to use and allowed users to investigate how individual variables influence simulated shooting probability.

December 1–2, 2026 — Final Verification and Submission

Summary of previous discussion:

The completed notebook was reviewed, and additional verification experiments were proposed to test the model's reliability.

These included:

Comparing deterministic shot classification with simulations containing zero human error.

Evaluating optimized shooting conditions using a different random seed.

Comparing shooting consistency before and after optimization.

Organizing the existing notebook into separate Python modules.

Creating a GitHub repository, README, and dependency list.

Final Project Specification

Inputs:

Release angle in degrees.

Release speed in meters per second.

Release height in meters.

Standard deviation of release angle.

Standard deviation of release speed.

Standard deviation of release height.

Outputs:

Basketball trajectories.

Made or missed shot classifications.

Simulated shooting percentages.

Shooting probability heatmaps.

Optimized release angle and speed at a fixed release height.

Interactive visualization of shooting conditions.

Model assumptions:

Two-dimensional projectile motion.

Constant gravitational acceleration.

No air resistance.

No basketball spin or Magnus effect.

Simplified rim clearance.

Normally distributed human shooting errors.

Fixed horizontal free throw distance.

Features removed from the original proposal:

NBA player statistics, player comparisons, and detailed spin modeling were excluded to keep the project focused on free throw physics, probability, and computational optimization
