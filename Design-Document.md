This is a more verbose version of the object design, written here for as a point of reference while designing the ShapeTapper program.

## Scenes

Scene transitions here (image to be created).
Temporary Scene list:
Start - Menu screen which includes the reset button, the "Start" (confusing) and "Help" buttons which go to the "Trial" and "Help" scenes respectively.
Trial - runs the trials.
Check - does file checks for validity of the configuration files.
Help - Gives a description of the experiment type (not really used as RA gives verbal instructions).
End - Checks if it's the end of a block or the end of the experiment and goes to the corresponding scene.

## Trial

Each trial can be set up differently depending on its corresponding line in the configuration file. Primarily, we can split the aspects into different parts:

### Fixation

1. Empty -- simply wait the period for stimulus onset
1. Flashing -- after certain conditions are met (person is looking at Eyelink, for example), the target image will be displayed briefly before the stimuli are presented.
1. Streaming -- After certain conditions are met, a stream of characters/symbols can be displayed, and a target (symbol, image, or character) will be amongst them. Columns will be added to the configuration file to allow adjustment of timing.

### Stimuli

Stimuli can be:
* dynamic (having multiple images cycling sequentially)
* static (having only one image for the duration)

In addition, they can have a mask which will linger after the stimulus is no longer displayed. This will be adjustable through the configuration file.

There can be multiple stimuli for each trial, and they can be set to display simultaneously or sequentially via the configuration file.

### Prompt

We can prompt for a button press or a letter, or not have a prompt at all.

## Configuration file

All trial settings can be adjusted via a comma delimited text file. The column information is listed below:
(todo: list columns in order)