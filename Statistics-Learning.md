When simulating a city, each vehicle is driving using a route computed by a navigation algorithm. Every navigation algorithm uses saved statistics regarding the expected time it takes to drive on each road or wait on each traffic-light (see "Navigation Algorithms" page). 

In order for our navigation to be robust, we want the saved statistics to be accurate to the actual time it might take to pass each road or traffic-light. To get accurate statistics, we learn them over the course of time.

We can learn the statistics just by running long simulations over and over again, each time measuring the time it took to pass every road and traffic-light at every time and assigning those values to the saved statistics. Since the navigation is done using the statistics, this will lead to different routes every time a simulation is run, creating different statistics, and the process keeps repeating until convergence.

The problem with this method, is that convergence is not guaranteed, and in each step we dismiss all previous measures.

The way we decided to address this problem is using learning rate.

The learning rate is a scalar alpha in [0,1], and every time we update the statistics, we update it like so:
***
    statistics <- alpha*(newMeasure) + (1 - alpha)*(statistics)
***

The value of alpha is determined using step decay. Step decay means:
***
    1) alpha <- 1.0
    2) Every 10 long simulations do:
        2.1) alpha <- alpha/2
***
That way, we start by not trusting the previous statistics at-all, and during training we start trusting them more and more, assuming that what we already learned is becoming more and more accurate.

This guarantees convergence, and hopefully more accurate statistics.

*The term step decay refers do the fact that alpha is not reduces after every simulation but after 10, so plotting alpha over the course on time yields a step-like graph.



