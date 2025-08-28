Welcome to the Gradient_descent_TURBOV2 wiki/Documentation!


# Ch: 1 general gradient descent and the math under the hood

In this chapter we will talk about the basics of gradient descent, and how to implement it: mathematically,In your C program and in the new (unstable) python library written in C.

CH: 1.1 what is gradient descent:


> Gradient descent is an optimization algorithm used to minimize a function (usually a "loss" or "cost" function in machine learning).  
> At a high level:
> - Imagine you’re standing on a mountain and want to reach the lowest valley (the minimum).  
> - The function you want to minimize is like the landscape.  
> - The gradient (mathematical derivative) tells you the slope and direction of steepest ascent.  
>
> Gradient descent means you move in the opposite direction of the gradient (downhill) step by step until you (hopefully) reach the minimum.  
> How it works:  
>
> Start with an initial guess for the parameters (e.g., weights in a model).  
> Compute the gradient of the loss function with respect to those parameters.  

> ### Game example:
>
> You’re an archer aiming at a target.
> Each arrow you shoot is a guess (parameters).
> The distance from the bullseye is the loss.
> After each shot, a guide tells you “a bit left, too high, move down” — that’s the gradient.
> You adjust your aim slightly (learning rate) and shoot again.
> Over time, your shots get closer to the bullseye (minimum).
