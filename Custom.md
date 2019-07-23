# How custom Terminal Welcome using Figlet:
:movie_camera: [TUTO YOUTUBE](https://www.youtube.com/watch?v=yz6n8TJgvLk&t=54s) :movie_camera: 

**1/ Install *figlet*:**
```
sudo apt-get install figlet
```
**2/choose a *font*:**
```
showfigfonts "text"
```

**3/Open and add command in *.bashrc*:**
```
code bashrc
```
(in .bashrc)
```
figlet -f "your font" "text"
```
(save .bashrc)

**4/Open new terminal**
