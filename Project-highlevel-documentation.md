# Assumptions

Cabzza is a web application which allows the user to perform Markowitz portfolio analysis.
The main target groups are students, stockjobbers and potentially scientists. For each of these groups there will be different set of functionalities and output presentation.

## Students
     
There is a lack of tools which allow the student to learn how to copmpute such analysis. Using our tool every student will learn how to perform portfolio analysis using preset data or provided on his own. Output presentation will consist of nice-looking step by step solution of such analysis like one Wolframalpha etc.

## Stockjobbers

This is the main part of our application. It will be using up to date data from external services containing daily rate of return for selected company / action. User will be able to configure it's own parameters such as risk factor and considerable return. After performing analysis a stockjobber will be able to determine wheter it is prfitable to buy desired actions of selected company or not. The output will consist of few chart visualising the profitability of selected portfolio with provided configuration.

User will be able to register and save it's portfolios. These portfolios will be tracked by our system and when some portfolio starts being prfitable, the stockjobber will get a notification.

## Scientists

This is a potential one. 
Our system will be tracking the entire stock and performing analysis using f.e. neural network so the scientist could make research on the stock's beaviour.
 
# Functionalities

## Considered done:

* Prototype of authentication and authorization
* MVP of front end
* MVP of computational model

## To do

* Performing portfolio analysis on preset data
* Output presentations for target groups
* Performing portfolio analysis on data from external services
* User profiles with their portfoilios etc.
* Research on effectiveness based on historical data etc.
* Extension with additional compuation models

# System architecture


## Development

![Integration environment](http://oi60.tinypic.com/5n22hh.jpg)
We use continuous integration as well as code quality tools. 

## Production
![Integration environment](http://oi62.tinypic.com/14b2ck1.jpg)


# Technologies used / to be used
* Spring MVC
* Spring Security
* Spring Data
* Bootstrap
* Sass
* R
* Apache Akka
* Jenkins 
* Sonar qube
* Varnish