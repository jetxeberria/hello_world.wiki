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








```


```