# sHome - DIY Smart Home System for Off-Grid Living #
sHome (short for Smart Home, pronounced shome) intends to be a software system for easily using integrated/miniature devices such as Raspberry Pi and Arduino to monitor and control devices around the Homestead.

## What is sHome? Why sHome? ##
I live off-grid and the primary intention of this system is to automate tasks around the property such as watering and lighting as well as monitoring the status of my off grid power systems.
### Why? ###
So far any task I want to perform on an RPi already has tackled by another user. sHome will allow you to easily turn any code into a module for easy and standardized access of data.

This way instead of reinventing the wheel for every custom device created, all that needs to be created is a simple module that outputs data in XML format. shNode and sHome will handle the rest.

### sHome consists of three main parts: ###
- sHome: The display client.
- shNode: The daemon running on individual hardware nodes for serving node data.
- shModules: Software modules called by shNode for collecting data and performing tasks.

## Where do I start? ##

- You need at least one piece of hardware running Linux, eg Raspberry Pi Zero collecting some sort of data
- Read the shNode wiki and install shNode
- Install one of my shModules or write your own for getting data from your hardware
- Install sHome to create a webserver to view/control your shNodes