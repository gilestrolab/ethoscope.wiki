In this page, we will learn:

* What is an ethoscope
* What are arenas
* How multiple ethoscopes are orchestrated by a node
* How to start an experiment
* How to start a video
* What are modules

**Other pages** explain how to [assemble](Builders) them and [set up the platform](Maintainers).

# The Ethoscope device

Ethoscopes are small devices based on [Raspberry pi](https://www.raspberrypi.org/) microcomputers.
They look like this:


![Device](http://gilestrolab.github.io/ethoscope/img/wiki/ethoscope-device.png)

Each device is effectively a small computer. It is important to understand that they will **perform the video tracking in real time and on their own**. The device shown of the right hand side is fully assembled and has a behavioural arena fitted.

# Arenas

The arena is the container where experimental animals will be held. 
It defines your experimental paradigm more than anything, so you ae quite likely to use different arenas to ask particular questions.
This is an example of an arena that can hold 20 fruit flies in 3x5x65 mm tubes:

![Arena](http://gilestrolab.github.io/ethoscope/img/wiki/ethoscope-arena.png)

I splitted the image to show day (left) and night (right) vision. 
A few important things about arenas:

* An arena contains **Regions Of Interest** (ROIs).
* Targets (black circles) are used to automatically define ROIs. Therefore, they need to be **always visible and sharp**.
* ROI definition is performed only when tracking starts, so **you cannot move your arena during an experiment**.
* The **top-left corner** of the image is always the corner with **no target**.


# Ethoscope Platform

The whole point of ethoscopes is that you can have many running independently. 
However, you need a way to start/stop/orchestrate them all.
The platform has a central computer, that we call **The Node** dedicated to this task.
Here is a simple diagram showing how the platform works:


It provides a **web interface** that:

![Platform](http://gilestrolab.github.io/ethoscope/img/wiki/ethoscope-platform.png)

* **Lists** all detected devices
* **Controls** a specific device (Select/Preview/Start/Stop)
* Silently **synchronises** and centralises the data from each device


The node runs all of these through a website, so you can simply control devices from your web browser as long as you connect to the same network and visit the node's address ("http://node" by default).

