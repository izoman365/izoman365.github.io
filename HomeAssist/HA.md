---
layout: default
---
[Back To Main Page](../index.md)


I Configured a virtual Machine to run Home Assist OS, setup smart devices to the hub, configured automations, and added AI plugins to create a localized smart home environment.
(In Progress)



# Setting up Home Assistant VM

I first need to make a virtual machine that has the OS running on it.
I do this by following the instruction on [The Home Assistant Installation Site.](https://www.home-assistant.io/installation/linux/)
Once the machine is booted up, the local site is available at homeassistant.local
![WelcomePage](WelcomeHub.png)

# Configuring the hub

Navigating to the site shows us a welcome screen.

Continuing through the prompts we set up our account to sign and Home Assistant scans the network for devices.

It then takes us to the main hub to set up rooms and add devices.

![MainHub](MainHub.png)


# Adding devices and rooms

I want to change the names of the rooms to better fit my needs so I head to Settings > Areas, Labels, & Zones 
Then I can edit the rooms and add more

![Rooms](Rooms.png)

Once my rooms are setup, I can go back to the Overview tab and click on the Devices discovered button on the right side to see the devices it found on the network.

Not all of my devices are automatically added and needs more integrations than the base Assistant has installed.
Under settings, there is the market place that will allow you install additional tools and integrations.

For my bedroom light, I needed to add an integration for Tuya and configure it.
Now I can add some automation to the devices.

## Note On Music Players

There is an integration for Music Assistant which allows for many different music playing services. (I used YT Music so I added that integration into my hub)

# Adding Automations

I added two automations.
One for waking up in the morning wake and the other for a night time wind down:
In the Overview tab, click the '+' icon and click 'create automation'.
There are two base automations you can make but my two were made from scratch.

This is the configuration for the automation to set an alarm for me to wake up at 9am daily.
![WakeUp](WakeUp.png)

I needed to add the MP3 file locally to the server so it would play. 


# Voice Assistant

The next step is setting up my home to be able to use device to take voice command around the home without sending data to third parties.
Note: Google devices do not allow this integration so do not use those.



# Adding AI Assistance to Home Assistant


