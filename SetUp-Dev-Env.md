# Steps:

## Step 1 Install the right software
* [Texteditor](https://atom.io/)
* [nodejs(LTS Version) & npm](https://nodejs.org/en/)
* [mongodb](https://www.mongodb.com/)

## Step 2 Get the Project
* [Clone the project from GitHub](https://github.com/BroProducts/faithQuiz)


## Step 3 Install dependencies
* open the cmd/terminal and type                            

`cd path/to/faithgame; npm install`

![cmdnpminstall](http://i.imgur.com/BSeuM3b.png)

## Step 4 Edit database config file
* If you have **process.env.MONGODB_URI** defined you dont need to change anything, if you want to use any other mongodb edit the connection string :

`module.exports = 'mongodb://<username>:<password>@<host>:<port>/<db>';`

Example:

`module.exports = 'mongodb://localhost:27017/db';`

![dbconffile](http://i.imgur.com/Tbc0UpQ.png)

## Step 5 Run the App
`npm start`

![cmdnpmstart](http://i.imgur.com/gJhfcsB.png)