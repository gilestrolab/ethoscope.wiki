In this page, we will learn:

* [What is an ethoscope](the-ethoscope-device)
* [What are arenas](arenas)
* [How multiple ethoscopes are orchestrated by a node](the-ethoscope-platform)
* [How to start an experiment](starting-an-experiment)
* [How to start a video](taking-videos)
* [How to read error messages](error-messages)
* [Working with modules](modules)
* [Data analysis](data-analysis)


**Other pages** explain how to [assemble](Builders) them and [set up the platform](Maintainers).

# The Ethoscope device

Ethoscopes are small devices based on [Raspberry pi](https://www.raspberrypi.org/) microcomputers.
They look like this:


![Device](http://gilestrolab.github.io/ethoscope/img/wiki/ethoscope-device.png)

Each device is effectively a small computer. It is important to understand that they will **perform the video tracking in real time and on their own**. The device shown of the right hand side is fully assembled and has a behavioural arena fitted.

# Arenas

The arena is the container where experimental animals will be held. 
It defines your experimental paradigm more than anything, so you are quite likely to use different arenas to ask particular questions.
This is an example of an arena that can hold 20 fruit flies in 3x5x65 mm tubes:

![Arena](http://gilestrolab.github.io/ethoscope/img/wiki/ethoscope-arena.png)

I split the image to show day (left) and night (right) vision. 
A few important things about arenas:

* An arena contains **Regions Of Interest** (ROIs).
* Targets (black circles) are used to automatically define ROIs. Therefore, they need to be **always visible and sharp**.
* ROI definition is performed only when tracking starts, so **you cannot move your arena during an experiment**.
* The **top-left corner** of the image is always the corner with **no target**.


# The Ethoscope Platform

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

# Starting an experiment

As you open the node home page you see an overview of the devices/platform. Here is an example in our lab:

![Homepage](http://gilestrolab.github.io/ethoscope/img/wiki/node-homepage.png)

I have annotated the three important regions:

A. Gives general information about the platform. Specifically, how many devices are detected, and what they are doing. In addition, it show the time. The time on the platform (i.e. the node) and the time on the machine you are accessing the node from (e.g. a tablet/phone) may be different.
**All devices get their time from the node**. Also, most likely, your platform will run on [GMT/UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) timezone.
At first, this seems a bit confusing, but it will save a **lot** of trouble. Otherwise, for instance, you could run through big issues if you changed from summer to winter time in the middle of an experiment. The bottom line is that **we stick to GMT/UTC** as a "platform time".

B. Is search box to filter devices in C. It filters all fields. Here, I wrote `"ETHOSCOPE_02"`, so it lists names starting with `"ETHOSCOPE_02"` (that is devices number [20-29]). You could also write `"stopped"` and list all `"stopped"` devices, or filter by user... It saves time and prevent errors when you have many devices.

C. Is a table listing all devices.
It shows how long each device has been in its status ("stopped"/"running"/...), When there data was backed up last. Who is the current user and where it is (this is defined manually when starting). `ip` and `id` fields are technical details mostly for the maintainers.


As you **click on a device name**, you enter the control page for this machine.
Here, you can, amongst other things, **start tracking**, **record video** and ** power off** the machine.

# Starting an experiment

Before you start you experiment, you want to check:

* That the machine is plugged and detected by the network (it should appear as "stopped" on the home page)
* That the arena is in place, well illuminated, and the targets are not occluded

When you click on start tracking, a "form" should appear:

![Experiment form](http://gilestrolab.github.io/ethoscope/img/wiki/starting-ethoscope.png)

It has four parts:

* **Experimental information** -- The are used as metadata. It is important to fill them if you want to keep track of who is using devices, and where they are.
* **Interactor**/stimulator -- This field is only relevant when you use **feed back loop** modules. If you perform just tracking (no stimulus delivery), select the `DefaultStimulator` (which does nothing). The others rely on specific hardware modules -- which we will not cover on this page.
* **ROI builder** --  This decides how to build the ROIs from the targets.
* **Tracker** -- which algorithm to use for tracking (only one available as of 01/03/2017)

In general, you can click on the "`+`" to display the description of an option/module.

# Taking videos

![Video form](http://gilestrolab.github.io/ethoscope/img/wiki/starting-ethoscope.png)

# Error messages

If you start many machine, you will have, at some point, some errors you need to fix.
Most of the time, the user interface will report the error and try to help you to fix it.

This is an example of a reported error:

![Target Error](http://gilestrolab.github.io/ethoscope/img/wiki/target-error.png)

The error is reported alongside an image, and you can see quite clearly that one of the targets is partially outside of the image. In addition, the error message, in red, states "...".
In this case, it is quite simple, you need to physically move the arena.

The common type of errors are:

* Something went wrong because of the target not being detected properly.
* You entered unexpected values in some of the forms (e.g. letters instead of numbers, fancy characters, a scheduler that is supposed to stop in the past...)
* The ethoscope cannot communicate with a module(See next section). This could mean the module is not powered or not connected to the ethoscope.
* More rarely, you will have a more obscure error for which you may need help from your maintainer. When appropriate, rebooting the device can also help.


# Modules

Sometimes, you will want to work with modules that can deliver stimuli in real-time feedback loops.
Many things depend a lot on what module you will be using, and you should be aware of the specific requirements of your device. However, there are also general points:
* **Warm-up** -- most modules will perform a "warm-up" round as you start tracking. This generally sends dummy stimuli in a set order. This allows you to check that stimuli delivery is working, and that is is performed in **the right order** (i.e.you have not mismapped ROIs).
* **Scheduler** -- All modules will allow you to define a time window when to perform the dynamic stimulus delivery. For instance, often you will want a baseline of several hours or days, and then perform your feedback loop experiment. There is a user interface calendar allowing you to define time windows, but you can also write advanced time window in a simple format. See the [scheduler documentation](Scheduler)


# Data analysis

In order to analyse ethoscope data, we have designed an `R` package called `rethomics`. Documentations and tutorial are available on [our website](http://gilestrolab.github.io/ethoscope/rethomics/)