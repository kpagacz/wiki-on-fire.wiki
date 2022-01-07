# Wiki On Fire
## Motivation and mission
_Join the society that loves the hottest articles from Wikipedia!_

**Wiki On Fire is an application that allows you to quickly and easily browse the hottest Wikipedia articles. With a minimalist and simple design, users can enjoy discovering interesting articles. To get the most visited, most edited articles, we communicate with the MediaWiki API. In addition to the basic activities related to managing the user's account (such as changing the password, email address, deleting and creating an account), the user can also create and name "playlists" with favourite articles. It will also be possible to add "like it" and comments to each article. In the future, we would also like to introduce functionality that allows users to recommend the most interesting articles.**

## Genesis
WikiOnFire originates from the mind of the four students tasked with creating an application as a part of their Computer Science Bachelor degree during the fall semester of the 3rd year. The task was to create a database-powered application and we decided to take a risky approach of creating something that steps outside of the usual students' comfort zone. 

We wanted our application to contact the outside world and the choice landed on Wikipedia. We decided we wanted our application to maintain dialogue with the Wikipedia API and show some data regarding it and the logical choice was to show - _so what are people interested in nowadays?_ 

## Architecture overview
We made a diagram with the application architecture that you can find here: https://miro.com/app/board/uXjVOXSCZJY=/
![architecture](https://user-images.githubusercontent.com/24480246/148620435-6fb9509c-97f8-4eef-a835-e9e0674e97e4.png)

Above is strictly the application part. Besides that, we also have developed a system of two lambda functions and a DynamoDB table, which are responsible for downloading data from Wikipedia and passing them onto the RDS database. The below diagram outlines the communication between these resources:
![Lambda architecture](https://user-images.githubusercontent.com/24480246/148620887-ee81e336-ec8b-4e5e-a530-7374711c5167.png)

