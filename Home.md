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
- I oriented ultraleap xr detector and vive camera such that their centers coincide. But now that I'm documenting, I realise I coincided it with the stable camera, the wrong one. The other camera is mobile (not sure if the tranformation is also changing, check)
   - **recommendation:** could attach ultraleap detector to camera but it highly will create TONS of errors :(



### SOLUTIONS TO COINCIDED PROBLEMS:
- There was a problem with multiplication, it wasn't working as expected. It turned out that Time.realtimeSinceStartup returns double but I assign the value to a float variable.
- Hands transformations neither changing in Unity interface nor in recorded data.
    - Turns out I can extract transformation via Ultraleap Hand Tracking SDK. The location given is some common reference point.
- Github push doesn't work due to the folder size. As the terminal recommends, there seems to be a solution from github about it. Check [this](https://git-lfs.com/) site.
![image](https://user-images.githubusercontent.com/64031659/216328758-6de63909-4783-43f1-8145-90d7205acd83.png)
    - Turns out I didn't need to include every folder and file. When opening the project in Unity editor, since I provide a remote library in settings, when I delete Library for example it loads everything from scratch. It takes more time for the project to boot but it works perfectly well. 

