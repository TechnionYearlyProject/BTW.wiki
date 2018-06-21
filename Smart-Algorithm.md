**Smart Traffic Light Manager Description**
***

Variables:



Overload: the calculated overload on a road

carsNum: number of cars on the road

carLength: the length of a car (this an arbitrary constant predetermined value), to simplify the calculation, all cars will have the same length.

stoppedCars: number of cars that stopped on the road.

movingCarsNum: the number of cars that are still moving on the road and did not stop yet.

roadLength: the length of the road.

passedLength: the distance that a car drive on the road since it entered the road until now.

roadAvarageSpeed: the average speed on the road. We can also put here the road's speed limit.

timeUntilStop: the time that will take the car to stop.


When a car enters the road, it has to pass all the length from the road start to the last standing car on the road:

lengthUntilStop = (roadLength – carNum*carsLength) – passedLength

the time that will take a car to stop is:

timeUntilStop = lengthUntilStop/roadAvarageSpeed

carOverload: every car gets a congestion factor that calculated by:

carOverload = [1-(lengthUntilStop/lengthFromStartUntilStop)]

it always satisfies the condition 0<= carOverload <= 1

totalOverload:

totalOverload = stoppedCars + sumOfAllCarOverloads

carsFitInRoad: the capacity of how many cars can the road contain.

carsFitInRoad = roadLength/carLength

and finally we will calculate the overload on the road:

roadOverload = totalOverload/carsFitInRoad

a car that stops added to the stoppedCars value and subtracted from the moving carsNumber.

carsLeft: in every opening of the trafficlight, according to the time it was opened we can know how many cars left the road. Every two second another car is leaving.

After the trafficlight closed again we will assign:

stoppedCars <-- max{0, stoppedCars-carsLeft}

algorithm explanation in words:

from the road perspective:

the weight of every standing car is 1. The weight of every moving car is the length it has drove  on the road divided by the whole road length. As the car drives more on the road its weight increases. We will decide on a constant length for a car and calculate how many cars the road can contain. A road with a full capacity which ever length it has, cannot have more cars enter to it. Therefore, the overload is calculation consider the road length and not only the number of cars on it. 
For every road we open all its traffic lights together. 


From the crossroad perspective:

After calculating the overload for each road, we have to calculate the overload for the whole crossroad. 
The crossroad works in periods. all periods has the same time. period is a time in which all the traffic light in the crossroad were open once.
The crossroad sums the overloads from all its roads, and then for every road it divides its overload in the sum and multiply by the period time. This is the time the road's traffic lights will be open in this period. Every period we will sort the roads such that the road with the most opening time will be open first, then the nest one, until we get to open the road with the least open time.
Every period time consist of an average open time for a road multiplied by the number of roads in the crossroad. For every period, a road that was opened less then the average time, save the difference, and sum it up all the differences from all the other periods. Evey few periods, we take that sum and multiply it by a factor, and then add the result to the time of the current period. This addition called compensation time. Every period will have no more than one compensated road.  We will define a compensation period as a collection of periods in which every road was compensated once. After a road was compensated, its compensation counter is assigned by zero. The compensations of the road will occure in the last periods of the compensation period.
For example, if a crossroad has four roads {r1,r2,r3,r4}, and a compensation period consists of 8 periods, then:
In period 5 we compensate road r1
In period 6 we compensate road r2
In period 7 we compensate road r3
In period 8 we compensate road r4
And then we start a new compensation period.

A traffic light with no cars will be opened only for the minimum time. This for the rare case when there is a car with a malfunction so it does not appear in our system.

To sum up, the algorithm for every period is:
***
    1)For every crossroad:

        1.1) For every road:

            1.1.1) For every car on the road:

                1.1.1.1) Calculate the car's overload

            1.1.2) sum all the cars overloads

        1.2) sum all the roads overloads

        1.3)for every road:

            1.3.1) roadOpentime <-- periodTime*(roadOverload/crossroadOverload)

            1.3.2)if(the road needs to be compensated)

                1.3.2.1) roadOpenTime <-- roadOpenTime + compensationTime

***
Then we continue to tick the clock until the next period.
