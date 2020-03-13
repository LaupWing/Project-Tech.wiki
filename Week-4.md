> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

In week 4 we had to research for linting and editor extensions and applying the MoSCoW method on our job story.

## Table of contents
* [Feedback](#feedback)
  * [Positive Points](#positive-points)
  * [Negative points (feedback)](#negative-points-feedback)
* [Taking the feedback and improving it](#taking-the-feedback-and-improving-it)
  * [Not clear when you can submit](#not-clear-when-you-can-submit)
  * [No feedback when wrong](#no-feedback-when-wrong)
  * [Font size to small](#font-size-to-small)

## Linting
I have already done some research for what kind of linting i would use. But I have made the choise not to use some linting program, because I have my own way of writing code which works very well for me. I have some weird spaces in my code to make it look clean and less headache for me (see code below).
```js
io.sockets.once('connection', async (socket)=>{
        console.log(socket.id, '----------connected')
        
        await setActiveUser(socket, req)
        await sendMatches(socket, req)
        await getMatch(socket)
        await initializeMessages(socket, req)
        
        // !!!!!!!!!!!!!!! Need realtime update to
        // ---Matches---
        socket.on('show detail',    (id)=>     getUserDetail(id, socket, req))

        socket.on('denied match',   ()=>       deniedMatch(socket, req))
        socket.on('accepted match', ()=>       acceptedMatch(socket, req))
        
        // ---Messages---
        socket.on('check messages', (id)=>     checkMessages(id, socket, req))
        socket.on('open chat',      (chatId)=> openChat(chatId, socket, req))
        socket.on('send message',   (msgObj)=> saveMsg(msgObj, socket, req, io))

        socket.on('disconnect',     ()=>{
            deleteUser(socket)
        })
}
```
I have done research and there isnt any linting setup that will work with this kind of code styling.
But I had to choose a Linting setup I would use the one that Brad Traversy recommends.

This includes:
* Prettier
* Airbnb (eslint) setup

Click the image below to see his video
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/SydnKbGc7W8/0.jpg)](https://www.youtube.com/watch?v=SydnKbGc7W8)

## Extensions
I have already installed a number of extensions in the past that i still use till this day.
These are:
* Python (debugging python)
* Vetur, Vue 2 Snippets (Vue tooling)
* Live server (build in server for vs code to view your site, aka hot reload)
* vscode icons (pretty icons)

**_vs code icons_**

![Progress1](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/icons_extension.png?raw=true)

**_live server_**

![Progress1](https://github.com/LaupWing/Project-Tech/blob/master/WikiImages/live_server.png?raw=true)

## List of Requirements
My main focus for this project is the signup and login process. But due more time on my hands and prior knowledge i have dedicated myself to making a fully fledge application. But ofcourse is the signup/login my main focus.
### Signup/Login (Must have)
* Signup proces in steps
* Signup warnings
* Signup indicator
* Keep user logged in when he/she has already logged in before (jwt)

### Chat (Should have)
* Realtime chatting
* Time indication
* Empty chat still saved (when someone opens a chat but not say anything #creepers)
* Sort message on time
* List of all messages
* Total unread messages

### Matching (Should have)
* Matching the right person according to preference
* List of all matches
* Popup when it is a match
* Total unopened matches