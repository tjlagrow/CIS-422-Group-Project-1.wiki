To start using Team Building Project, you'll need to get the code. Here's how.

# Getting Started

1. [Sign up on Github](https://github.com/join)
1. [Set up Git](https://help.github.com/articles/set-up-git/)

# How to Install:

## There are two ways to install based on knowledge level:

### What you will need for a non-coder users:

1. After Git has been installed, navigate to a local folder you would like to store the application (~ 427 MB).
1. Navigate to the [install executable](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/install.sh) and add the executable to the local file location.
1. To make sure the file will execute, run the command on terminal:
```
chmod +x install.sh
```
1. The file will clone the Git Repository, the necessary packages, and start React!
1. If a web browser does not open, navigate to http://localhost:9000 in your web browser to try it out!
1. Go to [User wiki](https://github.com/tjlagrow/CIS-422-Group-Project-1/wiki/User) if you need help navigating the application.

(Note: the install script requires Ubuntu, Mint or any Linux system that supports apt-get, Node.js and Python)

### What you will need for a knowledgeable users:
- Python3
- JavaScript
- nodejs
- React
- Babble
- Babble Core
- WebPack
- Files from our Repo


## How to install Python
https://www.python.org/downloads/
- Depending on your computer, this may come pre-installed.


## How to install Node
https://nodejs.org/en/download/package-manager/

Or, on Ubuntu-Linux:
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - 
sudo apt-get install -y nodejs
```


## How to install Babble, Babble Core, WebPack
```
npm install babble
npm install babble-core
npm install webpack
```


## How to install React
https://facebook.github.io/react/docs/installation.html

Or, on Linux:
```
npm install react
npm install react-dom
```


## How to get files from our Repo
```
git clone https://github.com/tjlagrow/CIS-422-Group-Project-1.git
cd CIS-422-Group-Project-1/Front_End
npm install
npm run build
node server
```

## How to build the software
```
cd Front_End
npm run build
```

## Run It!
```
node Front_End/server
```
Then go to http://localhost:9000 in your web browser to try it out!