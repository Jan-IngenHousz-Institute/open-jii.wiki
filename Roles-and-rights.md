This document describes which roles and rights are defined for the openJII platform.

_(Currently in drafting phase, changes can still be made. Nothing is final, information below is simply indicative.)_

# Experiments

The cental elements of openJII are experiments: these 'research projects' contain the researcher's goals, research methods and data. Experiments allow input from manual measurements, sensors, and various devices, to which multiple people can contribute. Within the experiment, all its research data is contained, which can be manipulated and analyzed, using data analysis functionalities in openJII.

## Experiment admin (owner)
An experiment is set up and owned by an 'admin' or 'owner' (interchangeable terms). This person has editing (admin) rights to the entire experiment. An experiment can also be shared among multiple owners or admins. 

### Experiment admin rights

The admin of an experiment can:
* Set up the scope, description, visibility and various metadata for the experiment 
* Connect and configure sensors and devices
* Configure (manual) measurement instructions
* Take (manual) measurements, as input for the experiment
* View all (sensor) data and manipulate and/or analyse these, within or outside of the openJII environment
* Adjust which parts of a hidden experiment can and cannot be viewed
* Appoint and edit other admins (owners)
* Appoint and edit 'members', who can view experiments and contribute to experiment data by taking (manual) measurements. Only the admin can edit these members and configure what they can and cannot view and contribute
* Provide 'viewing rights' or 'view tokens', which allow non-admins and non-members to view private (hidden) experiments
* Archive an experiment, removing it from the active experiments, but keeping the contents for (public) archiving purposes
* In some cases, the admin can request the removal of all experiment data, which requires approval from an openJII platform administrator


## Experiment member
An experiment member is appointed by an admin of an experiment. A member is someone who contributes to (manual) measurements and can support in setting up and configuring sensors and devices. Generally, a member is someone who takes measurements in a field (using the openJII phone app).

### Experiment member rights
A member of an experiment can:
* Take (manual) measurements, as input for the experiment (using the openJII phone app)
* Contribute comments, observations and other metadata by interacting with measurement instructions
* View (limited) experiment data (if the visibility is set to 'private')
* Connect and configure (limited) sensors and devices

## Experiment viewer
An experiment viewer is appointed by an admin of an experiment. A viewer is someone who can only view (limited) parts of an experiment and data while it is set to 'private'. The experiment admin decides what a 'viewer' can and cannot see.

### Experiment viewer rights (does not exist yet)
A viewer of an experiment can:
* View (limited) metadata of an experiment
* View (limited parts of) the (measurement, sensor, etc.) data contained in the experiment
* View (limited parts of) the analysis of data

# Protocols

Protocols are sets of instructions used for taking manual measurements (using devices such as MultispeQ). Protocols are written by protocol authors. Admins of experiments can link these protocols to their experiments and measurement instructions. Dynamic protocols are specific protocols that allow limited user input and adjustments when applying these protocols in experiments. The author decides which parts of dynamic protocols can be adjusted and within what range(s). Such dynamic protocols cannot be adjusted at the 'core level' by people other than the original authors.

## Protocol author

The author of a protocol contributes to the openJII platform by writing protocols that other users of the platform can view and utilize in their experiments. The protocol author has 'admin' rights over their own written protocols.

### Protocol author rights
A author of a protocol can:
* Create a new protocol
* Write and adjust relevant code contained within the protocol
* Set up which parts of a 'dynamic protocol' can be adjusted by the user, and to what degree, within what range(s)
* Write and edit metadata (eg: description, user instructions) for the protocol
* Adjust whether the protocol is hidden (visible to author only) or publicly viewable and usable
* Remove a protocol, which requires approval from an openJII platform administrator

## All openJII users
All openJII users can:
* View the repository of protocols
* Utilize one or multiple protocols in experiments
* Adjust limited settings within a dynamic protocol, to fit their specific needs within an experiment. These settings are only saved within their experiments and do not affect the base ('core of the') dynamic protocol

# Devices and sensors

_This part will be written later_