In this document you can find my code for the subject Backend of Project Tech for the HVA. 

HERE IS A LIVE LINK OF MY APP: https://dating-app-manager.herokuapp.com/

## Table of contents
* [1.0 Project Introduction](#10-project-introduction)
* [2.0 My Job Story](#20-my-job-story)
  * [2.1 Goals](#21-goals)
    * [2.1.1 Must Have](#211-must-have)
    * [2.1.2 Should Have](#212-should-haveextra-stuff)
  * [2.2 Technologies](#22-technologies)
* [3.0 How to use](#30-how-to-use)
  * [3.1 Installation](#31-installation)
  * [3.2 Making Dummy Data](#32-making-dummy-data)
* [4.0 Folder structure (Where can I find what)](#40-folder-structure-where-can-i-find-what)
* [5.0 Some code explaination](#50-some-code-explaination)
  * [5.1 JWT & Middleware](#51--jwt--middleware)
    * [5.1.1 Packages used](#511-packages-used)
    * [5.1.2 JWT](#512-jwt)
    * [5.1.3 Middleware](#513-middleware)
  * [5.2 Image Solution](#52-image-solution)
    * [5.2.1 Packages used](#521-packages-used)
  * [5.3 Saving users on server (realtime purposes)](#53-saving-users-on-server-realtime-purposes)
    * [5.3.1 Packages used](#531-packages-used)
    * [5.3.2 Sockets](#532-sockets)
    * [5.3.3 Keeping track of users](#533-keeping-track-of-users)
  * [5.4 Data Structure](#54-data-structure)
    * [5.4.1 Packages used](#541-packages-used)
    * [5.4.2 User Data](#542-user-data)
    * [5.4.3 Message Data](#543-message-data)
## 1.0 Project Introduction
This project is about making a full stack dating app using node. Every student has to choose **one** job story to round out/work on. Eventually all the job stories will be combined to one fully fletched dating app.

## 2.0 My Job Story
I have chosen the Job Story 

>**_When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love._**

As you can see the i mainly focus on the signup part and login part of the whole application.

### 2.1 Goals
What are my goals for this project(what do i want to show eventually), and what do want to do if i feel extra motivated.
#### 2.1.1 Must Have
*   Signup Page
    *   Progressivley enhanced Signup
    *   Saving Users to the Mongo via signup form
*   Login Page
    *   Correctly loggin Users in

#### 2.1.2 Should Have(extra stuff)
*   Matching(matching mechanisme)
*   Showing Users to match
*   Chatting

### 2.2 Technologies
What are the technologies that will make the process of making my job story easier?
#### Must Have (part)
These technologies are use mainly for the Signup and Login Page
| Name        | Type           | What does it do  |
| ------------- |:-------------:| -------------------------------:|
| Nodemon      | Dev |For hot reloading it saves time to automatically see changes |
| env-cmd      | Dev |Loading my .env files so i can use them during development |
| Bcrypt      | Prod      | Saving the user valuable information encrypted |
| JWT | Prod      | Making tokens to confirm the user. User can use this token to login |
| Express | Prod    | Server where my apps run on |
| BodyParser | Prod    | Parsing the info that the user has sended via the signup |
| Mongoose | Prod    | Library for using mongodb to save users and making models/schemas|
| Multer | Prod    | Loading user files (mainly for images) |
| Validator | Prod    | Validate diffrent kinds of data types |
| form-data | Prod    | Express cant use formdata so i need this package to parse it for me |
| jsonwebtoken | Prod    | generate token for user login |
| pug | Prod    | templating engine, for generating html pages from the server |
| node-fetch | Prod    | So i can use fetch syntax for node |
#### Should Have (part, extra stuff)
These technologies are use mainly for the Mathing, Chatting and stuff.
| Name        | Type           | What does it do  |
| ------------- |:-------------:| -------------------------------:|
| Socketio      | Prod |Realtime data, so that user can chat in realtime and see matches in realtime |

## 3.0 How to use
For an explaination how the 
### 3.1 Installation
```
git clone this repo

npm install 

make your config directory with a .env file with the following: 
PORT=YOUR_PORT
MONGODB_URL=YOUR_MONGO_URL
JWT_SECRET=YOUR_JWT_SECRET

npm run dev
```
### 3.2 Making dummy data 
If you want to make dummy data to populate your database with dummy users. Run the following:
```
npm run createDummy
```
Your database will be populated with the follwing dummy users:
```js
const users = [
    {
        image: '1.jpeg',
        name: 'Gerard',
        email: 'gerard@hotmail.com',
        password: 'test123',
        age: 30,
        minAge: 25,
        maxAge: 50,
        gender: 'male',
        gender_preference: 'female'
    },
    {
        image: '2.jpg',
        name: 'Kees',
        email: 'kees@hotmail.com',
        password: 'test123',
        age: 40,
        minAge: 18,
        maxAge: 60,
        gender: 'male',
        gender_preference: 'female'
    },
    {
        image: '3.jpeg',
        name: 'Marjolein',
        email: 'marjolein@hotmail.com',
        password: 'test123',
        age: 18,
        minAge: 18,
        maxAge: 50,
        gender: 'female',
        gender_preference: 'male'
    },
    {
        image: '4.jpg',
        name: 'Henk',
        email: 'henk@hotmail.com',
        password: 'test123',
        age: 45,
        minAge: 30,
        maxAge: 50,
        gender: 'male',
        gender_preference: 'both'
    },
    {
        image: '5.jpg',
        name: 'Thierry',
        email: 'thierry@hotmail.com',
        password: 'test123',
        age: 25,
        minAge: 18,
        maxAge: 35,
        gender: 'male',
        gender_preference: 'both'
    },
    {
        image: 'johny_bravo.png',
        name: 'Johny Bravo',
        email: 'johny@hotmail.com',
        password: 'test123',
        age: 22,
        minAge: 18,
        maxAge: 40,
        gender: 'male',
        gender_preference: 'both'
    },
    {
        image: 'lois.jpg',
        name:'Lois',
        email: 'lois@hotmail.com',
        password: 'test123',
        age: 38,
        minAge: 22,
        maxAge: 55,
        gender: 'female',
        gender_preference: 'both'
    },
    {
        image: 'malone.jpg',
        name:'Toasty Malony',
        email: 'toasty@hotmail.com',
        password: 'test123',
        age: 24,
        minAge: 18,
        maxAge: 30,
        gender: 'male',
        gender_preference: 'male'
    },
    {
        image: 'marge.jpg',
        name: 'Marge Simpson',
        email: 'marge@hotmail.com',
        password: 'test123',
        age: 45,
        minAge: 30,
        maxAge: 50,
        gender: 'female',
        gender_preference: 'male'
    },
    {
        image: 'misty.png',
        name: 'Misty',
        email: 'misty@hotmail.com',
        password: 'test123',
        age: 18,
        minAge: 18,
        maxAge: 50,
        gender: 'female',
        gender_preference: 'female'
    },
]
```
Want to add or remove your own users? Do it in the users variable in the file `createDummyData.js`. To add image to use add it in the images file in the dummyData directory.

## 4.0 Folder structure (Where can I find what)
All the files below can be find in the `App` directory. Here are all the files related to the project itself.
* 📁**db:** The mongoDB connection
* 📁**middleware:** All the middleware for the routes
* 📁**models:** The mongoose data models used by this project
* 📁**public:** The clientside code (I wont explaint it futher in this document, see frontend)
* 📁**routes:** Routes that will be used in the express server
  * 📁**app:** Files that app.js file uses
    * 📁**utils:** Some utility functions that some routes files uses
    * 📄**app.js** Main interface. Mainly used for chatting and chatting. Its only accesible when user is logged in
    * 📄**auth.js** Login and signup routes 
* 📄**index.js** Main entry point for the app. Here lives the initialization of the express server.

## 5.0 Some code explaination 
I will not explain all my backend code for this project, because it will otherwise cost me alot of time just to document it. So i just documented some parts of the backend code, where I am the most proud of.

### 5.1  JWT & Middleware

#### 5.1.1 Packages used:
* jsonwebtoken
* mongoose

I have only used JWT once before and this was a great opportunity to practice it. I used JWT to save uses for login purposes. The user that has logged in can go the website for a week long without loggin in back again. This is done with the help of cookies and JWT. 

#### 5.1.2 JWT
Every user model instance has an `generateAuthToken()` method can be activated to create an token. The method creates an token by using the user._id (id from mongodb) and a JWT_SECRET which lives in the `.env` file. This function automatically adds the token to the users `tokens` property and updates the user in the databse (`user.save()`). And finally this function returns the token. 
This token is 7 days valid.

This method will run on 2 occasions. When the user is loggin or after the signup.

**📁models>📄users.js**
```js
// line 113
userSchema.methods.generateAuthToken = async function(){
    const user = this
    const token = jwt.sign(
        {
            _id:user._id.toString()
        }, process.env.JWT_SECRET, 
        {
            expiresIn: '7 days'
        })
    user.tokens = user.tokens.concat({token})
    user.save()
    return token
}
```

After every generated token, the server will send a cookie that generated token to the client to save it. This cookie is also set to 7 days to expire.

**📁routes>📄auth.js**
```js
// line 61
const token = await user.generateAuthToken()
res.cookie('dating_token',token,{
   httpOnly:true,
   maxAge: (24*7) * 60 * 60 * 1000 // 7 days in miliseconds because it is in miliseconds
})
```
#### 5.1.3 Middleware
Before the user can acces the homepage he/she has to be logged in in prior sessions. This is checked by using the cookie which has been set after the user logged in or signed up.  

The check is done in the server with middleware. See below.

**📁routes>📄app.js**
```js
// line 7
.get('/',auth, (req,res)=>{
```
Before it goes to the part where the page is rendered there is an additional step named the `auth`. This a middleware which checks the `req` object for an cookie. The `auth` function extracts the token from the cookie which is attached to the `req` object. After that it verifyfies the token with the JWT_SECRET. If all is good the a user will be quered from the database `const user = await User.findOne({_id: decoded._id, 'tokens.token': token})`. The user will be attached to the req object for later use `req.user = user` (**NOTE:** _I also can use sessions here to save the user to req.session, but i totally forgot about sessions_)
If one of the steps in the try block fails, the catch block will be execute and redirects the user to the login page

**📁middleware>📄auth.js**
```js
// line 4
const auth = async (req,res,next)=>{
    
    try{
        const cookie = req.get('cookie')
        const token = cookie
            .split(';')
            .find(c=>c.includes('dating_token='))
            .trim()
            .split('dating_token=')
            .filter(x=>x!=='')[0]
        const decoded = jwt.verify(token, process.env.JWT_SECRET)
        const user = await User.findOne({_id: decoded._id, 'tokens.token': token})
        if(!user){
            throw new Error()
        }
        req.session.user = user
        delete req.session.user.password
        delete req.session.user.tokens
        req.token = token
        next()
    }
    catch(e){
        res.redirect('/login')
        // res.render('test')
    }
}
```
### 5.2  Image solution

#### 5.2.1 Packages used:
* form-data
* node-fetch

Because saving an image to the database is usually not what you want (it costs alot of data) i outsourced my images to imgur. This may be not the most advanced piece of code but I was partically very proud of this one because it solved a big problem which i was researching for a long time. This function makes a post request to an api. This api needs an base64 encoded images and will return a live link where he image will be hosted. 
So the only thing i need to save in my own database is that one link.

```js
const imgurBase64Upload = async(base64)=>{
    const url      = 'https://api.imgur.com/3/image'
    const form     = new FormData()
    const cliendId = '8a49497fbb1b7c4'
    form.append('image', base64)
    const options = {
        method: 'POST',
        body: form,
        headers:{
            Authorization: `Client-ID ${cliendId}`
        }
    }
    const res   = await fetch(url,options)
    const json  = await res.json()
    return json.data.link
}

module.exports = imgurBase64Upload
```
### 5.3 Saving users on server (realtime purposes)
#### 5.3.1 Packages used:
* socketio
* mongoose

#### 5.3.2 Sockets
I have an dedicated file where i load in all the socket related functional. 

**📁routes>📁app>📄socket.js**
```js
// line 19
exports.sockets = (req,res)=>{
    const io = req.app.get('socketio')
    io.sockets.once('connection', async (socket)=>{
        console.log(socket.id, '----------connected')
        
        await setActiveUser(socket, req)
        await sendMatches(socket, req)
        await getMatch(socket)
        await initializeMessages(socket, req)
        
        // !!!!!!!!!!!!!!! Need realtime update to
        // ---Matches---
        socket.on('show detail',     (id)=>     getUserDetail(id, socket, req))

        socket.on('denied match',    ()=>       deniedMatch(socket, req))
        socket.on('accepted match',  ()=>       acceptedMatch(socket, req, io))
        socket.on('get all matches', ()=>       sendMatches(socket, req))
        
        // ---Messages---
        socket.on('check messages',  (id)=>     checkMessages(id, socket, req))
        socket.on('open chat',       (chatId)=> openChat(chatId, socket, req))
        socket.on('send message',    (msgObj)=> saveMsg(msgObj, socket, req, io))

        socket.on('disconnect',      ()=>{
            deleteUser(socket)
        })
    })
}
```
As you can see once the user has entered the main interface of the website a log has been executed to see which user has been logged in. This happends in the connection part of socketio. Aftere the `console.log` the first thing that happends is the setup. The setup are the asynchronous functions see below.

**📁routes>📁app>📄socket.js**
```js
// line 24
await setActiveUser(socket, req) // Set up the user on the server
await sendMatches(socket, req) // Send all his/her matches
await getMatch(socket) // Send one matching person
await initializeMessages(socket, req) // Send all his/her messages
```
#### 5.3.3 Keeping track of users
When the user connects when entering the website, he/she will be added to a big object which will be held in the server.
The socket.id will be used as an key in this object. First the function will check if there already is one user with that id otherwise the fucntion will add one on the server with user_ in front of the socket id. The fitlterByNeeds function is a function that will find all the possible matches for this user according to the users his/her preferences (see code block below the setActiveUser code block)

**📁routes>📁app>📄user.js**
```js
const setActiveUser=  async(socket, req)=>{
    if(!activeUsers[`user_${socket.id}`]){
        const filterForUser = await filterByNeeds(req)
        activeUsers[`user_${socket.id}`] ={
            couldBeAMatch:   filterForUser,
            currentMatching: null,
            matchedUsers:    null,
            userId:          req.session.user._id
        }
    }
}
```

**📁routes>📁utils>📄filterByNeeds.js**
```js
module.exports = async (req)=>{
    const dbFiltered = req.session.user.gender_preference === 'both' 
        ?   await User.find({})
                .where('age').gte(req.session.user.minAge).lte(req.session.user.maxAge)
                .where('gender_preference').in(['both', req.session.user.gender])
                .where('minAge').lte(req.session.user.age)
                .where('maxAge').gte(req.session.user.age)
        :   await User.find({})
                .where('gender').equals(req.session.user.gender_preference)
                .where('gender_preference').in(['both', req.session.user.gender])
                .where('age').gte(req.session.user.minAge).lte(req.session.user.maxAge)
                .where('minAge').lte(req.session.user.age)
                .where('maxAge').gte(req.session.user.age)

    return dbFiltered
        .filter(user=>{
            return !req.session.user.seen.some(seen=>seen.userId.equals(user._id)) && !req.session.user._id.equals(user._id)
        })
}
```
### 5.4 Data Structure 
#### 5.4.1 Packages used:
* mongoose(models)

In my database i have 2 collections: messages, and users. In the users collection i have stored my users and in messages are all the chatrooms stored.

#### 5.4.2 User Data
Most of data of the user is quite self explanatory. The only one standing out are the keys `tokens` and `seen`.
* **Tokens:** Here are all the tokens stored. Everytime a user logs in a token will be added. If a user logs out this token will be removed. There are only more than one token if the user logs in on another device or other browser.
* **seen:** Here are all the users stored that the user has swiped yes or no; the users that this user has "seen". This list is used to determine which users to show to this particular user by filtering out the user he already has seen.  
```js
// Sample data
{
    "_id" : ObjectId("5e6f62801150f52ef896636e"),
    "email" : "gerard@hotmail.com",
    "password" : "$2b$08$RzhxIi2f4K/NGw97jKets.GRNW/IKCEsrdyGxytOmvW9tJKADiLGK",
    "age" : 30,
    "minAge" : 25,
    "maxAge" : 50,
    "name" : "Gerard",
    "gender" : "male",
    "gender_preference" : "female",
    "images" : [ 
        {
            "url" : "https://i.imgur.com/yy5RlnQ.jpg",
            "mainPicture" : true
        }
    ],
    "tokens" : [ 
        {
            "_id" : ObjectId("5e7106fbc471d717e4aec60c"),
            "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZTZmNjI4MDExNTBmNTJlZjg5NjYzNmUiLCJpYXQiOjE1ODQ0NjU2NTksImV4cCI6MTU4NTA3MDQ1OX0.dqNi9fDFSd4tiGH97DGC-tzDaCTLKdkJx69VjL3Gogk"
        }
    ],
    "seen" : [ 
        {
            "clicked" : true,
            "userId" : ObjectId("5e6f62801150f52ef896636f"),
            "status" : "accepted"
        }
    ],
    "deniedList" : [],
    "acceptedList" : [ 
        {
            "userId" : ObjectId("5e6f62801150f52ef896636f")
        }
    ],
    "__v" : 31
}
```

#### 5.4.3 Message Data
Every item in this data collection is a chatroom of two users. In chatroom there is always 2 values only the two userId's. These two id's are ofcourse the two users that are chatting with each other, or not! There is a possibily that one user has open a chat but never sended message. These chats will also be saved and only the user that opened the chat and never sended something will see this chat in his chatlist. Thats why there is an `emptyChat` key property. 

In the messages array are the messages send by the users. The message objects are quite basic the only key that is odd is the read key, thats only for an indication if the other user has read this message or not .
```js
// Sample Data
{
    "_id" : ObjectId("5e7106bcc471d717e4aec60a"),
    "chatRoom" : [ 
        ObjectId("5e6f62801150f52ef896636e"), 
        ObjectId("5e6f62801150f52ef896636f")
    ],
    "emptyChat" : [ 
        {
            "date" : ISODate("2020-03-17T17:17:43.169Z"),
            "userId" : ObjectId("5e6f62801150f52ef896636e")
        }
    ],
    "messages" : [ 
        {
            "read" : true,
            "message" : "Heey",
            "date" : ISODate("2020-03-17T17:19:58.570Z"),
            "userSended" : ObjectId("5e6f62801150f52ef896636e")
        }, 
        {
            "read" : true,
            "message" : "Heey",
            "date" : ISODate("2020-03-17T17:20:06.320Z"),
            "userSended" : ObjectId("5e6f62801150f52ef896636f")
        }, 
        {
            "read" : true,
            "message" : "Test",
            "date" : ISODate("2020-03-17T17:20:08.626Z"),
            "userSended" : ObjectId("5e6f62801150f52ef896636e")
        }, 
        {
            "read" : true,
            "message" : "heey",
            "date" : ISODate("2020-03-17T17:21:03.069Z"),
            "userSended" : ObjectId("5e6f62801150f52ef896636f")
        }, 
        {
            "read" : true,
            "message" : "Heey",
            "date" : ISODate("2020-03-17T17:21:07.096Z"),
            "userSended" : ObjectId("5e6f62801150f52ef896636e")
        }
    ],
    "__v" : 5
}
```

