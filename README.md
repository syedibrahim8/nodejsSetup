# Node.js setup guide 🎯

This guide provides steps to install and manage multiple versions of **Node.js** on various platforms using tools like **nvm (Node Version Manager)**.

---
**Node.js** is an **open-source**, cross-platform **JavaScript runtime environment** that allows you to run JavaScript code outside of a web browser. It is widely used to build fast, scalable server-side and networking applications.


Welcome to **Node.js setup guide** - here is the  step by step guide for the setup of node.js
 
**Step 1** : Visit the official node.js website from your browser. 

Click on this link to visit node.js website 🔗https://nodejs.org/en

**Step 2** : Click on the download button from the top.

# **For Linux** 🐧

- Select Get Node.js® 
|v22.20.0 (LTS)|
 for 
|Linux|
 using 
|nvm|
 with 
|npm|

- Open Linux terminal and execute given commands.

#Download and install nvm:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```
#in lieu of restarting the shell
```
\. "$HOME/.nvm/nvm.sh"
```
#Download and install Node.js:
```
nvm install 22
```
# 🧪 To verify node.js version in Linux.
To make sure Node.js and npm (Node package manager) are installed correctly, run this commands

#Verify the Node.js version:
```
node -v 
```
- Should print "v22.20.0".

#Verify npm version:
```
npm -v 
```
- Should print "10.9.3".

If the output is same then the setup of **Node.js** for **linux operating system** is now complete✨

# For Windows 🪟
- Select Get Node.js® 
|v22.20.0 (LTS)|
 for 
|Windows|
 using 
|Docker|
 with 
|npm|

- Open **cmd** and execute the given commands.

Docker has specific installation instructions for each operating system.

Please refer to the official documentation at 🔗https://docker.com/get-started/

#Pull the Node.js Docker image:
```
docker pull node:22-alpine
```
#Create a Node.js container and start a Shell session:
```
docker run -it --rm --entrypoint sh node:22-alpine
```
# 🧪 To verify node.js version in windows.
To make sure Node.js and npm (Node package manager) are installed correctly, run this commands

#Verify the Node.js version:
```
node -v
```
- Should print "v22.20.0".

#Verify npm version:
```
npm -v 
```
- Should print "10.9.3".

If the otput is same, then the setup of **Node.js** for **Windows operating system** is now verified & complete✨  

**📚Resources**

https://nodejs.org/en

https://github.com/nvm-sh/nvm

https://github.com/coreybutler/nvm-windows

Happy coding! 💻🎉
