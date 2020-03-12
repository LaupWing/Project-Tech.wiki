> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

During this week I have mainly worked on perfecting the login/signup part. I have already set up the backend for loggin in and signing out (it even spaces it on the backend). I got some feedback from my fellow classmates and thats what I have worked on this week.

## Table of contents
* [Design](#design)
  * [Color research](#color-research)
  * [Ux](#ux)
* [Live Review](#live-review)
* [Technology Stack](#technology-stack)
  * [Must Have](#must-have)
  * [Should Have](#should-have)
* [Linters](#linters)
## Feedback
During the creation of my design i had the following guidelines in mind:
* Bright Colors
* Divide signup in multiple steps
* A Clear indication where the user is in the signup
### Color research
The first thing i did was googling images of bright colors and dating colors. What i found out after that was that the colors that were mainly used are an combination of colors aka gradients. Especially the colors that Instagram uses. So i have used the colors of Instagram as my primary color scheme
_**Gradient**_
![insta gradient](https://i.pinimg.com/originals/a3/1e/47/a31e470fc1911b2d1c4e683155216716.png)
_**Colors**_
![colors](https://cdn.dribbble.com/users/240329/screenshots/2732464/attachments/554108/instagram-color-palette.jpg)

### UX
I have already done some ux research for the signup and login page during week 1, so i already had a ux design in mind when working on this. 

My main goals for ux are:
* Easy Signup by splitting up the signup proces
* Indication of where the user is in his signup
* Some help/info when the user has done something wrong durin signup

_**Login**_

As you can see the login sceen is as basic as it can. Just login with email and password. If the user doesnt have an account he can click on the link below to be redirected to the signup page
![login ux](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/login.png?raw=true)

_**Signup**_

The signup page is a bit more complex than the login. 
In the signup page the input fields for signing up is devided in multiple parts.'
1. Login info (email,password,confirmpassword)
2. General info(name, gender, age)
3. Profile Image(image)
4. Preference (minAge, maxAge) in partner

During signup the user can see his/her progress in signing up by looking at the number at the top and the progress indicator on the bottom. 

**Note: the following is still under construction**

* If one field is completely done the hearht will be filly visible
* If one of the field is filled in incorrectly it will have a red-ish color
![login ux](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/signup.png?raw=true)

## Live Review
**Note:** There are still some things missing in the static prototype like: Progresbar on the bottom, and login page(login page was quite basic so i left that out)

[Click here to see the static prototype of this project](https://laupwing.github.io/Static-Dating-Site/)

## Technology Stack
Because of my prior knowledge of node i didnt had to make a lot of research for the libaries i need for this project. 
I have splite the technolgies in two parts:
* **Must have:** Mainly the signup and login
* **Should Have:** This is used for the chat and matching (if i got more time i will add this besides my main goals)
### Must Have (part)
These technologies are use mainly for the Signup and Login Page
| Name        | Type           | What does it do  |
| ------------- |:-------------:| -------------------------------:|
| Nodemon      | Dev |For hot reloading it saves time to automatically see changes |
| env-cmd      | Dev |Loading my .env files so i can use them during development |
| Bcrypt      | Prod      | Saving the user valuable information encrypted |
| JWT | Prod      | Making tokens to confirm the user. User can use this token to login |
| Express | Prod    | Server where my apps run on |
| BodyParser | Prod    | Parsing the info that the user has sended via the signup |
| Mongoose | Prod    | Library for using mongodb to save users |
| Multer | Prod    | Loading user files (mainly for images) |
| Validator | Prod    | Validate diffrent kinds of data types |
| form-data | Prod    | Express cant use formdata so i need this package to parse it for me |
| jsonwebtoken | Prod    | generate token for user login |
| pug | Prod    | templating engine, for generating html pages from the server |
| node-fetch | Prod    | So i can use fetch syntax for node |
### Should Have (part, extra stuff)
These technologies are use mainly for the Mathing, Chatting and stuff.
| Name        | Type           | What does it do  |
| ------------- |:-------------:| -------------------------------:|
| Socketio      | Prod |Realtime data, so that user can chat in realtime and see matches in realtime |

## Linters
The choise for Linters is all desribed in the video below (by Brad Traversy).
The linters/formatters used in this tutorial is the one i would use IF I WANTED.

I have chosen not to use a eslint or airnbn style guide personnaly, thats because i have my own way of code styling principles. This applies only to the individual part of this project. For the group project i will use the code styling setup below (also watch the youtube video for more explaination)

These are:
* Prettier (extension)
* Eslint 
* Airbnb style guide  
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/SydnKbGc7W8/0.jpg)](https://www.youtube.com/watch?v=SydnKbGc7W8)