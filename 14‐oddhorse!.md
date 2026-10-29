🤫🤫🤫

# Week 1

# Week 2

# Week 3

# Week 4

# Week 5

# Week 6
As we discussed in class, I explored Swift Charts to model the data that my phone throwing app collects. It works great—was super easy!

Unfortunately, I think I need to pick a different idea for an app. the sensors I have access to don't seem accurate enough to get the results I want.

# Week 7

# Week 8
Was unsure how to put a fresh spin on video manipulation. [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) individually filters each frame as they come in and just stitches them together at the end, which I thought I might be able to use to my benefit. Maybe something that inserts other photos from your camera roll as frames?

I decided to make the video degrade in resolution with a slider! I had to figure out how to render the frame between downscaling and upscaling it, because directly chaining them together as transforms just undoes them essentially. This exact problem is something I've run into in a lot of programmatic graphics manipulation software! I also added controls to change the resizing filter, because that really makes the outcome look different!