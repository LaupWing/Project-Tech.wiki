> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

In week 2 i have made decisions which technologies i will use and the design u will use for the final product.

## Table of contents
* [Design](#design)
  * [Tinder](#tinder)
  * [Lexa](#lexa)
  * [Relatieplanet](#relatieplanet)
  * [What i have learned after the research](#what-i-have-learned-after-the-research)
* [First Drawnings](#first-drawnings)
  * [Sitemap](#sitemap)
  * [Wireflow](#wireflow)

## Design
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

### Tinder
Tinder has its signup and login both on their homepage located. If a user clicks on either login or signup a pops appears with the options to login/signup. This popup looks identical between the two scenarios.
#### Findings of tinder
* Bright Colors like red, orange and purple
* Signup and Login is the same Popup
* Big Image of happy people on the background
* Colored overlay on background image

_**Home Screen**_
![tinder homescreen](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/tinder.png?raw=true)
_**Signup/Login**_
![Tinder signup/login](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/tinder2.png?raw=true)

### Lexa
Lexa also has an popup styled login page. But the Signup was diffrent, in the signup page you sign up by answering questions by this so called coach. When you finish a question you are able go to the next question. I like this way of signing up because it doesnt feel like a chore because it is a washing list of questions.
#### Findings of Lexa
* Also very bright colors are used in this design mainly pink
* Questions instead of an basic form for signup
* Signup is splitted up multiple parts so it doesnt feel like an chore
* Progression bar in the signup

_**Home Screen**_
![Home screen](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/lexa.png?raw=true)
_**Login Screen**_
![Login](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/lexa2.png?raw=true)
_**Sign up with progression bar**_
![Sign up](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/lexa3.png?raw=true)

### Relatieplanet
On the website of Relatieplanet you have multiple buttons and call to action where you can either signup or login. On the home page you have a small card which asks you immediatly for your preference in a partner. Like gender and age. In the top navigation you have an button with loggin and and signup up. 
When you click on login you got a screen with a login and a signup form. When you only click on the signup button you land on a mainly signup page.
#### Findings of Relatieplanet
* Colors like red and pink
* Multiple signup possibilities on homescreen
* Login and signup on the same page

_**Home Screen**_
![Home page](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/relatieplanet.png?raw=true)
_**Login Screen**_
![Login](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/relatieplanet2.png?raw=true)
_**Singup Screen**_
![Signup](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/relatieplanet3.png?raw=true)

### What i have learned after the research
* Dating sites use mainly bright/colorful colors like purple red orange
* Split up the signup in multiple steps for reducing stress when signing up
* Progression bar for indication during signup
* Popup when something goes wrong during sign up


## First Drawnings
### Sitemap
Below you can see my sitemap of my part. As you can see the user enteres the url of the website and will navigate to either the signup/login or the homepage depending on the existence of JWT (JSON web token)
![Signup](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/sitemap.jpg?raw=true)
### Wireflow
In my part the user lands first on the login screen. If the use has an account he can login, otherwise he can click on the link below the form to switch to the signup page.
The signup page has multiple layers to make the signing proces a bit easier on the brain.
![Signup](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/wireflow.jpg?raw=true)