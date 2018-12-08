* [A. Home](https://github.com/jetxeberria/hello-world/wiki/)    
* [B. Global Index](https://github.com/jetxeberria/hello-world/wiki/global-index)  
---
#### Index
* [1. Memory](https://github.com/jetxeberria/hello-world/wiki#1-memory)  
* [2. Git](https://github.com/jetxeberria/hello-world/wiki#2-git)  
* [3. Common Usage](https://github.com/jetxeberria/hello-world/wiki#1-memory)  
* [4. Common Usage](https://github.com/jetxeberria/hello-world/wiki#1-memory)  
* [5. Common Usage](https://github.com/jetxeberria/hello-world/wiki#1-memory)  
* [6. Common Usage](https://github.com/jetxeberria/hello-world/wiki#1-memory)  
* [7. Common Usage](https://github.com/jetxeberria/hello-world/wiki#1-memory)  

# [1. Memory](https://github.com/jetxeberria/hello-world/wiki/Memory)
  * [1.1 Monitor memory usage](https://github.com/jetxeberria/hello-world/wiki/Memory#11-monitor-memory-usage)  
  * [1.2 Clean APT Cache](https://github.com/jetxeberria/hello-world/wiki/Memory#12-clean-apt-cache)  
  * [1.3 Remove old kernel](https://github.com/jetxeberria/hello-world/wiki/Memory#13-remove-old-kernel)  
  * [1.4 Remove packages and dependencies no longer required](https://github.com/jetxeberria/hello-world/wiki/Memory#14-remove-packages-and-dependencies-no-longer-required)  

# [2. Git](https://github.com/jetxeberria/hello-world/wiki/git)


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

## Link to a file/directory:
With *ln*:
* For a file   
```
ln /absolute/path/of/target_file link_name
```
* For a directory use symbolic links   
```
ln -s /absolute/path/of/target_file_or_folder link_name
```
Example:   
```
ln -s /home/jetxeberri/Documents/Studies/Informatica/ROS/ ~/ros_dir
```

## Open folder manager (GUI)
```
xdg-open /folder/path
```
or
```
nautilus /folder/path
```

## Share a file (without user privileges)
Add 'usershare owner only = false' to section '[global]' of file /etc/samba/smb.conf

Restart samba service:
```
sudo service smbd restart
```

## Show an image:
```
xdg-open image_file
```
xdg-open opens the Gnome open viewer, that points to Eye of Gnome, that could be faster called as:

```
eog image_file
```
## Managing PDF's

### Opening files:
```
gnome-open pdf_filename.pdf
```

### Converting files:

#### **pdf** to **png**

```
gs -sDEVICE=png16m -dTextAlphaBits=4 -r300 -o a.png a.pdf
```

#### **pdf** to **jpg**
```
gs -sDEVICE=jpeg -dTextAlphaBits=4 -r300 -o a.jpg a.pdf
```
* For multiple pdf files, add: %03d to a.jpg file:
```
gs -sDEVICE=jpeg -dTextAlphaBits=4 -r300 -o a%03d.jpg a.pdf
```

### Transforming PDF's

Note: If the file doesn't conform to Adobe's published PDF specification 'pdftk' will throw an error. Then it would be better to use 'gs' command by default ([source](https://linuxcommando.blogspot.com.es/2014/01/how-to-split-up-pdf-files-part-2.html)):
```
gs -sDEVICE=pdfwrite -dNOPAUSE -dBATCH -dSAFER -dFirstPage=1 
-dLastPage=4 -sOutputFile=outputT4.pdf T4.pdf
```

Alternatively: with pdftk ([source](https://linuxcommando.blogspot.com.es/2013/02/splitting-up-is-easy-for-pdf-file.html)):  

#### Install pdftk
```
sudo apt-get update
sudo apt-get install pdftk
```

#### Select pages from pdf to another pdf
'cat' and 'output' are pdftk's arguments
```
pdftk myoldfile.pdf cat 1 2 4-5 output mynewfile.pdf
```
#### Split full pdf in separated pages
```
pdftk myoldfile.pdf burst
```

#### Merge separated pages in a pdf
```
pdftk pg_0001.pdf pg_0002.pdf pg_0003.pdf pg_0004.pdf pg_0005.pdf output mynewfile.pdf
```

### Changing nautilus shortcuts

Change 'delete' shortcut to need just the 'delete' key and not <shift> + delete that was by default.

- Copy original file to have backup of default values.
```
cp ~/.config/nautilus/accels  ~/.config/nautilus/accels_original
```

- Open file:
```
vim ~/.config/nautilus/accels
```
- Find the order that you want to change. In this case it is <Actions>/DirViewActions/Delete.

```
cat -n ~/.config/nautilus/accels | grep Delete
     5	; (gtk_accel_path "<Actions>/DirViewActions/Trash" "Delete")
    35	; (gtk_accel_path "<Actions>/DirViewActions/LocationDelete" "")
   133	; (gtk_accel_path "<Actions>/DirViewActions/Delete" "<Shift>Delete")
```
- Change last order to new one. To do so, edit the file:
```
vim ~/.config/nautilus/accels
```
- New line (Remove semicolon!):
```
   133 (gtk_accel_path "<Actions>/DirViewActions/Delete" "<Shift>Delete")
```

- Restart nautilus
```
nautilus -q && nautilus &
```

----
[Go Up](https://github.com/jetxeberria/hello-world/wiki)