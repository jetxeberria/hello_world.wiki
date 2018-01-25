Welcome to the hello-world wiki!

# Git


- Include link
```
[linkname](link)
```

- Include picture
```
![picturename](location)
```

- Upload picture to git repository
  * Go to a folder
  * Clone the repository. By SSH or by HTTP
```
cd /path/to/folder
git clone https://github.com/jetxeberria/hello-world.git
```
  * Go into the automatically created folder and copy there the desired image
```
cd hello-world
mv ~/path/to/image ./
```
  * **git push** the image
```
git add imagefile
```
  * **git commit** add the commit
```
git commit -m "Upload first image"
```
  * **git status** check local and remote repositories differences
```
git status
```
  * **git push** the commit to the remote repository
```
git push
```
Create a new repository on the command line: 
Go to the local folder ([Source](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)):

```
git init
git add .
git commit -m "first commit"
```

Go to github.com and create a new repository and in the Quick Setup (automatically displayed) copy the repository name

```
git remote add origin git@github.com:jetxeberria/repository_name.git
git push -u origin master
```

## SSH
Some times it lose its configuration. If publickey permission problems are there, follow [this steps](https://stackoverflow.com/questions/2643502/git-permission-denied-publickey)
  * cd ~/.ssh
  * ssh-keygen
  * cat id_rsa.pub | xclip
  * Go to "git" website, to the SSH parameters configuration. [Here](https://github.com/settings/keys)
  * Press "new publickey" and paste the generated key
  * git config --global user.name "jetxeberria"
  * git config --global user.email "jetxebemen@gmail.com"


# Common usage

## Show an image:
```
xdg-open image_file
```
xdg-open opens the Gnome open viewer, that points to Eye of Gnome, that could be faster called as:

```
eog image_file
```

## Converting files:

### **pdf** to **png**

```
gs -sDEVICE=png16m -dTextAlphaBits=4 -r300 -o a.png a.pdf
```

### **pdf** to **jpg**
```
gs -sDEVICE=jpeg -dTextAlphaBits=4 -r300 -o a.jpg a.pdf
```
* For multiple pdf files, add: %03d to a.jpg file:
```
gs -sDEVICE=jpeg -dTextAlphaBits=4 -r300 -o a%03d.jpg a.pdf
```
----
[Go Up](https://github.com/jetxeberria/hello-world/wiki)