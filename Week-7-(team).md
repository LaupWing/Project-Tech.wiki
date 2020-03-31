> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

In this week we had to combine our job stories in 1 complete and fully functional dating app. I have never worked in an team before so i had to learn alot about collbrating with github. So i this week i mainly did some research about collabrating with github and made agreements with my team for the project rules like linting and code style.

## Table of contents
* [Agreements](#agreements)
  * [Linting and code style](#linting-and-code-style)
  * [es6 and english](#es6-and-english)
  * [Sources Agreements](#sources-agreements)
* [Github](#github)
  * [Github Teamwork](#github-teamwork)
  * [Sources Github](#sources-github)
* [Feature](#feature)
* [Topic](#Topic)
  * [Sources Topic](#sources-topic)
## Agreements
### Linting and code style
For linting we chose to only use `prettier`. We all downloaded the prettier extension and we had our own prettier rules file to apply. We all had the option activated that it will lint on every save.

![format on change](https://github.com/LaupWing/Project-Tech/blob/def2d5c0151025c10a41be76efd14cc7e12c1ec1/WikiImages/save_on.png?raw=true)

**_Linting Rules_**
```json
{
  "tabWidth": 2,
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true
}

```

### es6 and english
We all agreed to use es6 as a code standard for this project and commits and comments has to be in english.

### Sources Agreements
* _Prettier · Opinionated Code Formatter. (n.d.). Retrieved March 31, 2020, from https://prettier.io/_

## Github
To make use of collabrators in github i had to learn about branches, pull requests, pull reviews and branch commits.
I have followed this weeks assignments to learn more about those topics. 

### Github Teamwork
In our team we all work on the github of [kjell](https://github.com/KjellRuiter/realfacefeature). Within this repo we build all our branches on top of the development branch. So we merge our own branches into this development branch. But before we can merge our branch we need to make a pull requests. This pull requests needs at least 2 reviews before it is able to merge to the development branch.

**_2 reviews at least_**
![2 reviews](https://github.com/LaupWing/Project-Tech/blob/1cb8156232459b8ddd33bad6f3a22b5b1b4c9e53/WikiImages/2reviews.png?raw=true)

### Sources Github
* _The Net Ninja. (2017, June 18). Git & GitHub Tutorial for Beginners #11 - Collaborating on GitHub. Retrieved from https://www.youtube.com/watch?v=MnUd31TvBoU_
* _Understanding the GitHub flow · GitHub Guides. (n.d.). Retrieved March 31, 2020, from https://guides.github.com/introduction/flow/_
* _Team, T. G. T. (2020, February 28). Managing merge conflicts. Retrieved from https://lab.github.com/githubtraining/managing-merge-conflicts_

## Feature
My initial job story includes making the signing up and login functional. But within this team we already had someone who did the register and login, so i have switched to the matching part for the team project.

So my new feature is:

* Matching user based on the gender
* Saving Matched User
* Checking if it is a match
* Displaying all the matches

## Topic
For the topic during this team project i chose: 
`
 Try to implement some sort of relation database in mongdbo
MongoDB has a document structure, so it’s really hard to get relations inside mongo.` 

I will use mongoose and its build in virual relation between collections to make some sort of relation.

### Sources Topic
* _The Complete Node.js Developer Course (3rd Edition). (n.d.). Retrieved March 31, 2020, from https://www.udemy.com/course/the-complete-nodejs-developer-course-2/_