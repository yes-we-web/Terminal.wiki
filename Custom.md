# How custom Terminal Welcome using Figlet:
:movie_camera: [TUTO YOUTUBE](https://www.youtube.com/watch?v=yz6n8TJgvLk&t=54s) :movie_camera: 
 
**:one: Install *figlet*:**
```
sudo apt-get install figlet
```
**:two: choose a *font*:**
```
showfigfonts "text"
```

**:three: Open and add command in *.bashrc*:**
```
code bashrc
```
- (in .bashrc)
```
figlet -f "your font" "text"
```
- (save .bashrc)

**:four: Open new terminal**
