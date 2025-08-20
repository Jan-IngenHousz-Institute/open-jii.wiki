This document describes terminology used in the openJII platform.
_This is a draft version and contents can still be changed. Nothing is final, it is merely indicative._

# openJII data platform
The openJII data platform is an online, digital data platform that supports researchers in conducting plant research. The data platform is aimed at supporting and conducting research of measurement data related to plants - and photosynthesis specifically.

## Data platform
Here are terms to clarify what we mean with the data platform

### Platform
An online, digital environment that can link various sources of data to each other and to users. The digital platform allows people to register user accounts and use various functionalities that the platform offers. The openJII platform, specifically, allows for connecting hardware such as sensors and measurement devices, to retrieve data, which the users can view, manipulate and analyze.

### Data
In line with the general aim of JII, most of the data collected on openJII is related to plant research - specifically photosynthesis. Data is gathered using measurements via devices and sensors, or manual observations and measurements. The collected data provide input for further manipulation and analysis via the digital platform's data analysis functionalities, or for analysis outside the openJII platform. Next to data around measurements, metadata can be entered, modified and collected for further analysis.

### Metadata
Metadata are all the data describing the 'meta' elements of plant research, such as the research subject (plant species, varieties), descriptions of the research setup, the used devices and sensors, and manually added datapoints such as experiment conditions. In general, metadata describe everything outside the measurement data coming from devices and sensors. Whereas most collected measurement data is almost illegible for human beings (until further analysis), metadata makes sense to humans.

## Experiments
Experiments are collections of measurement data, with added metadata, describing a single research project. Although a broad research project may consist of multiple experiments outside of the openJII context, we use the term 'experiment' here to describe the equivalent of a narrow research project: with a core research subject, research question and hypothesis. A research project can consists of multiple openJII experiments. One openJII experiment generally focuses either on a single (or limited, related) plant species, or a single mechanic and linked hypothesis, to research. _(TBD)_ An experiment in openJII is created by an admin (owner), can grow to have multiple admins (owners) and can be fed with measurement data by invited 'members' to the experiment. An experiment is 'public' by default, meaning that all openJII users can view the (meta)data therein. The creator of an experiment (called 'admin' or 'owner') can choose to maintain privacy on the experiment for a limited duration, during which time the experiment is invisible to other openJII users, except those who are granted 'viewing rights' to the experiment.

### Experiment admins (owners)
An experiment is set up and owned by an 'admin' or 'owner' (interchangeable terms). This person, an openJII user, after creating an experiment on the openJII platform, has editing (admin) rights to the entire experiment. An experiment can also be shared among multiple owners or admins. The original admin needs to appoint other registered openJII users as fellow admins, who then also receive full editing rights (including the right to remove another, or even the original, admin of the experiment).

### Experiment members
An experiment member is appointed by an admin of an experiment. A member is someone who contributes to (manual) measurements and can support in setting up and configuring sensors and devices. Generally, a member is someone who takes measurements in a field (using the openJII phone app). An experiment member has 'viewing rights' to an experiment if it is set to 'private'.

### Experiment viewers
An experiment viewer is appointed by an admin of an experiment. A viewer is someone who can only view (limited) parts of an experiment and data while it is set to 'private'. The experiment admin decides what a 'viewer' can and cannot see.


### Private and public
openJII strives for open science and openness in general. Therefore, all newly created experiments are 'public' by default, and can be viewed by all openJII users. However, in some cases researchers can choose to maintain privacy while setting up, conducting and analyzing research. This can be due to disclosure agreements with specific partners. To limit the options for keeping experiments private however, all private experiments can be set to 'private' for a limited time (called 'embargo' or deadline). This deadline can be extended manually (and indefinitely) by the admin of an experiment, but never too far in the future. This should lead to all private experiments becoming public and 'open' automatically after a while (after the embargo deadline is met and not extended manually), thus promoting the open and public nature of plant research.


## Users
Users are people who register to join the openJII data platform. A user, after registration, can login to the data platform and use various functionalities. Not all functionalities on the openJII platform are accessible or usable by everyone. Anyone is free to register a user account with openJII, regardless of their background (academic researcher, amateur researcher, farmer, commercial, enthusiast, etc.). openJII reserves the right to remove user accounts in case they violate terms and conditions for the openJII data platform, or for any other reason that openJII deems valid. _(TBD)_

### User registration
openJII users can register an account via various authentication methods, including (but not limited to) their ORCID account. This allows for easily linking their openJII account to their academic identity. ORCID is an external and independent service not affiliated with openJII, that provides academics with a single identity across a range of academic and academia-related services.

### Log in
openJII user can log in using various authentication methods, using their email (and a login token received via email), an external identity provider (such as Google, Apple, Microsoft [and GitHub], and others). If ORCID allows it, users can also login using their ORCID account.

## (More to follow)

***

# Hardware
Devices, sensors and other hardware connected to the internet and capable of transmitting and/or receiving data (ie: Internet of Things, or Edge Computing) can, in limited cases, be linked to the openJII data platform. openJII aims to allow its users to connect a variety of internet connected hardware to their experiments, so as to provide measurement data and other data for the experiment.


## Sensors
Sensors form a specific subgroup of hardware, which form a core focus for the hardware connectivity options with the openJII data platform. Sensors are (passive, autonomous) devices capable of sensing and/or measuring physical properties. In general, sensors can record, indicate, or otherwise respond to these physical properties. In openJII terminology, sensors are generally autonomous and require no significant human intervention or actions after setting up and connecting them to the openJII platform. This is opposed to 'devices', which do require human action in order to function.

## Devices
Devices are hardware that can contain sensors and require regular human intervention or action, in order to function and collect (or transmit) data. In other words, the equivalent of 'manual sensors', or 'user activated sensors'.

### Protocols
Some sensors and devices require protocols to function. Protocols are sets of (machine) instructions for devices, in order to take specific measurements. openJII supports distribution and application of such protocols, in order for autonomous and manual sensory devices to function properly.

## Other devices
Besides regular sensor devices, openJII can support 'other devices'. These are explicitly outside the domain of sensors and sensory devices, but rather provide functions to support other hardware. Eg: networking hubs, signal transmitters, battery packs, other peripherals.

## Actuators
(TBD) Actuators are the opposite of sensors: they perform actions in the physical world, to manipulate some physical property. An advanced sensory device, for example, could be remotely controlled to adjust its physical orientation or location. Eg: a remote controlled, movable camera. Whether and how the platform supports sending signals to actuators is not yet defined.

(More will be added later)

