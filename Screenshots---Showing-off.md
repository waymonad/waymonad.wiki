# This page is just to show progress/sample features

---

### Things I did by accident that are now a feature

I was working on `view`/`greedyView` implementation and accidently mapped the same workspace to two outputs.
That looked weird, so I implemented a logic that will give the layout a box centered the respective outputs with width and height being the minimum from all outputs the workspace is shown on.

Now it's a feature!
![Workspace on two outputs](https://i.imgur.com/FD53fWa.jpg)

### Things I actually did as features
* Windows will be centered into the layout box if they are too small
    ![gnome-calculator centered](https://i.imgur.com/zHCA1aV.png)
* Windows that don't want to get small enough, get forcefully scaled into position
  
  Also, `ProxyView` to display a window a second time, interactive but will not set sizes 
    ![wayland terminal forcefully scaled](https://i.imgur.com/ak86ZVx.png)