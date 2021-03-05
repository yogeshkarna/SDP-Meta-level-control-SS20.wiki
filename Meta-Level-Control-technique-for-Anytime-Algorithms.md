# [SDP] Meta-Level Control technique for Anytime Algorithms
Anytime algorithms are those algorithms which provide a trade-off between time of computation and the quality of the solution. In real-time real-world use-cases, the decision of when the anytime algorithm has to be interrupted so as to yield the "best" solution (with respect to time and quality) is decided by meta-level control.

Previous work on meta-level control were primarily focused on significant amount of offline work, which made it infeasible for real-time problems. The task of preprocessing before initializing the anytime algorithm, requires execution and evaluation of all the plausible instances of the use-case. This is computationally expensive, time consuming and infeasible and incompatible with any changes to the problem in hand.

In this project, we have followed the paper in the reference to develop an meta level control based on online performance prediction for the anytime algorithms which do not involve huge pre-processing, but it would predict the utility of the solution based on two factors namely, quality and time factor, and find the optimal stopping point.

A solution of average quality produced by the algorithm in 1 second has more utility than a solution of high quality produced after an hour. This is the main gist of how the stopping point decided by the meta-level control helps in solving such problems.



Reference: Svegliato, J., Wray, K. H., & Zilberstein, S. (2018). Meta-level control of anytime algorithms with online performance prediction. In IJCAI International Joint Conference on Artificial Intelligence (Vols. 2018-July). https://doi.org/10.24963/ijcai.2018/208