Welcome to the ML-Data-Collection-via-VR wiki!


### Hardware related  TIPS:
- A link [here](https://www.vive.com/nz/support/vive-pro-hmd/category_howto/connecting-a-usb-device.html) on how to connect c-type Ultraleap cable to Vive Pro


### FRESH TIPS:
- for github push error "Authentication required : You must have push access to verify locks error.", use: 
```
$ rm .git/hooks/pre-push
$ git push
```
- Other commands:
```
$ git pull --rebase origin main
$ git push --set-upstream origin main
```

### CURRENT SITUATION AND ISSUES:
- I want all three snapshots (images, hand data, array data) to simultaneously happen; all next in line must happen at the exact same moment.
    - I can perhaps provide this by putting all work done in updates inside a single object's update by getting the references of those objects via bulk object get of the scene (there existed such method in Unity Scripting SDK as far as I remember). 
    - A helpful link can be found [here](https://www.youtube.com/watch?v=f5GvfZfy3yk).
- I want to stick the text that explains the height to be reached per scene to the headset's right bottom corner. I want it to change per scene change and that is what is challenging because my previous attempt on this created run time error that blocked a recording script's action.
    - My first hypothesis is that if I hold a static class that holds a text for it and put it on the camera object, on each scene change (there was a script for it), I will call this script's static text and update it as I want which will then be apparent automatically since render is done from that spesific class.

### SOLUTIONS TO COINCIDED PROBLEMS:
- There was a problem with multiplication, it wasn't working as expected. It turned out that Time.realtimeSinceStartup returns double but I assign the value to a float variable.
- Hands transformations neither changing in Unity interface nor in recorded data.
    - Turns out I can extract transformation via Ultraleap Hand Tracking SDK. The location given is some common reference point.
- Github push doesn't work due to the folder size. As the terminal recommends, there seems to be a solution from github about it. Check [this](https://git-lfs.com/) site.
    - Turns out I didn't need to include every folder and file. When opening the project in Unity editor, since I provide a remote library in settings, when I delete Library for example it loads everything from scratch. It takes more time for the project to boot but it works perfectly well. 

