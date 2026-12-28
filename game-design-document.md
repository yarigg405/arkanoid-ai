# Arkanoid — Game Design Document

## Core Rules
- Paddle: controlled by horizontal mouse movement; X-coordinate constrained to [-8, 8]
- Ball: initial speed of 8; upon collision with the paddle, the rebound direction depends on the point of impact
- Bricks: 5 rows × 10 columns;
- Every brick has a health parameter, default = 1.
- Every hit discrease brick's health by 1. 
- Brick disappear when health < 1/
- Score: +10 points for each brick destroyed

## Numerical values (can be changed from inspector)
| Parameter 		| Value |
|-----------		|-------|
| Ball speed 		| 8 	|
| Paddle speed 		| 12 	|
| Number of points 	| 10 	|

## Features
- Menu scene for level select
- Do not do audio effects
- do not do pause screen
