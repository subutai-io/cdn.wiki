


**Requirement: CDN (gorjun) can be set for LinuxOS and MacOS.**

•    Install Go Programming Language:
1.    Download the package from https://golang.org/dl/
2.    You can find the installation instructions for each OS in the following link: https://golang.org/doc/install

The next step is to set your GOPATH environment variable:
1. Go to the home directory, for example with following command: `cd ~`
2. Run `sudo nano .bashrc`. 
You will see the content of the file `.bashrc`. Go to the end of it.
3. Add the following lines to it:
```
GOPATH=”/home/yourUserName/go”
export GOPATH
```
4. Press `CTRL+X`, then `SHIFT+Y`, and `ENTER` to save and close it.
Note: after you change your .bashrc you need to restart your computer.
5. Open new terminal window and check your `go` again with the command `go env`. You must see the line `GOPATH=/home/yourUserName/go`.


Now, in order to start with the beginnings, you need to download gorjun repo on your computer. Follow these steps:
1. Make sure you have `git` installed on your system. To install it use `sudo apt-get install git`
2. Run `go get github.com/subutai-io/gorjun` 

Then, start your CDN server:
1. Open terminal
2. Go to opt directory `cd /opt`
3. Create the folder (that will be our database) with command: `sudo mkdir gorjun`
4. Give the gorjun directory read/write permissions using this command: `sudo chmod –R 777 /opt/gorjun` 
5. Now we have to open gorjun repo directory: `cd $GOPATH/src/github.com/subutai-io/gorjun`
6. Start your CDN server with `go run main.go`

In order to establish and test your connection with CDN, follow these steps:
1. Generate your own GPG key

You can generate GPG key using the Subutai E2E plugin in your browser.
Export the key on your computer then open terminal window in its directory and import the key by using a command: `gpg –import gpgKeyFileName.asc`

2. Create a bash script (a file with `.sh` extension)

Fill it with the script from the following link: https://github.com/subutai-io/cdn/wiki/Authentication#registration
and substitute KEY with your _public_ GPG key (KEY=”your public key”).

3. Run your bash script

Before you run the script you have to give it the executable rights: `sudo chmod +x script.sh`.
Then run the script by typing: `./script.sh` but make sure that your CDN server is running in the parallel terminal window).

4. Check in the logs of server that you have registered on it. 

You are all set now. 