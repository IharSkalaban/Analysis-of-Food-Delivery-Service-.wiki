##  In this repository we use test data from the " Food delivery service":
* I want to analyze  and calculate several important indicators using only SQL that characterize its performance
* Visualize the obtained values with the integrated Redash interface and compile the final dashboard

I will place the solution for each task in individual .txt files
***
### Database schema

![1](https://i.ibb.co/K6Dr75s/2023-01-24-214337-negate.jpg)

***
### Case Study 1

First, let's analyze how fast the audience of our service is growing, and look at the dynamics of the number of users and couriers. 

Task:

For each day presented in the user_actions and courier_actions tables, calculate the following indicators:

1. The number of new users and the number of new couriers.
2. The total number of users for the current day and the total number of couriers for the current day.

_Comparing absolute values is not very convenient. Let's calculate the dynamics of indicators in relative values._

3. Increase in the number of new users, new couriers.
4. Increase  of the total number of users, total number of couriers.


[1] [New Users and Couriers](http://redash.public.karpov.courses/embed/query/21240/visualization/32378?api_key=kwweD6rAYkwh215CzXgdZF8wmmjgW6Lus0Q0WgKK&)

[2] [Total Users and Couriers Growth](http://redash.public.karpov.courses/embed/query/21240/visualization/32379?api_key=kwweD6rAYkwh215CzXgdZF8wmmjgW6Lus0Q0WgKK&)

[3] [New Users and Couriers Change by Date, %](http://redash.public.karpov.courses/embed/query/21240/visualization/32391?api_key=kwweD6rAYkwh215CzXgdZF8wmmjgW6Lus0Q0WgKK&)

[4] [Total Users and Couriesr Crowth by Date, %](http://redash.public.karpov.courses/embed/query/21240/visualization/32392?api_key=kwweD6rAYkwh215CzXgdZF8wmmjgW6Lus0Q0WgKK&)


The solution can be found in this [file](https://github.com/IharSkalaban/Analysis-of-Food-Delivery-Service-/blob/main/New%20Users%20and%20Couriers.txt)


