## fit():
* The stopping point is initialized as the last time step (In worst case scenario, the anytime algorithm requires forever to compute the best solution).
* A performance model which is responsible for performance projection is passed along by the user. In the sample implementation, we have used linear regression to predict the utilities of the future solutions.
* Intrinsic value is calculated by multiplying the quality of the solution with the corresponding multiplier.
* Time cost is calculated by taking the exponential of the product of the time cost multiplier and the number of time steps.
* Utility of the function is calculated as the difference of intrinsic value and time cost.
* The next utility and the current utility are measured and if the difference is less than 0, then the previous solution is the optional solution and the utility and corresponding stopping point along with the flag “The optimal stopping has been found” are returned.

## plotting()
* The plotting() function takes the stopping point and utility values and plot the performance profile of the solution at the optimal point.
