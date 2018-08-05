This is a more verbose version of the object design, written here for as a point of reference while designing the ShapeTapper program.

## Scenes

Scene transitions here (image to be created).
Temporary Scene list:
Start - Menu screen which includes the reset button, the "Start" (confusing) and "Help" buttons which go to the "Trial" and "Help" scenes respectively.
Trial - runs the trials.
Check - does file checks for validity of the configuration files.
Help - Gives a description of the experiment type (not really used as RA gives verbal instructions).
End - Checks if it's the end of a block or the end of the experiment and goes to the corresponding scene.

## Network Communication (MATLAB)

Communication is done using sockets. String messages are passed between MATLAB and Unity to control Eyelink and Optotrack. MATLAB is responsible for recording Eyelink and Optotrack data.

## Trial

Each trial can be set up differently depending on its corresponding line in the configuration file. Primarily, we can split the aspects into different parts:

### Fixation

1. Empty -- simply wait the period for stimulus onset
1. Flashing -- after certain conditions are met (person is looking at Eyelink, for example), the target image will be displayed briefly before the stimuli are presented.
1. Streaming -- After certain conditions are met, a stream of characters/symbols can be displayed, and a target (symbol, image, or character) will be amongst them. Columns will be added to the configuration file to allow adjustment of timing.

### Events

Events can be:
* dynamic (having multiple images cycling sequentially)
* static (having only one image for the duration)

In addition, they can have a mask which will linger after the event image is no longer displayed. This will be adjustable through the configuration file.

There can be multiple events for each trial, and they can be set to display simultaneously or sequentially via the configuration file.

### Prompt

We can prompt for a button press or a letter, or not have a prompt at all.

### Trial Progression

1. Fixation is presented
1. Once either the onset time has passed, or any special condition (Eyelink, presentation of the target, etc) is satisfied, the stimuli will be presented
1. A secondary condition may be added, which will present any secondary stimuli
1. A prompt will be shown if desired, to ask for input from a user
1. Feedback can be given to the user in order to let them know if the trial was good or not.
   1. If the trial was poor, the trial may terminate early and provide immediate feedback. Ideally, any problems will be identified in the program and made known.
1. If the Trial is invalidated at any point, the Trial should be able to terminate and the trial configuration will be added to a pool of trials to be re-run. Regardless of the validity of data, the response times and tapping data for that trial will be recorded. Any bad trials will be indicated by a flag.
1. Proceed to the next trial.

## Configuration file

All trial settings can be adjusted via a comma delimited text file. The column information is listed below. Additional description is added to avoid confusion:

1. block
1. trial
1. feedback
1. practice
1. block_percentage
1. block_feedback
1. time_to_respond
1. too_slow_image
1. dyn_mask1
    * dynamic mask means that these images are displayed sequentially for the duration of an event.
1. dyn_mask2
1. dyn_mask3
1. dyn_mask4
1. dyn_mask5
1. loop_trial
    * whether or not to keep looping through events for the duration of the trial.
1. e1_x_pos
1. e1_y_pos
1. stimulus_onset
    * the period of time before the events begin to appear, not used when fixation is conditional (e.g. Eyelink)
1. e1_image
1. e1_rotation
1. e1_scaling
1. e1_is_target
1. e1_is_dyn_mask
1. e1_on_time
1. e1_dyn_mask_time
1. e1_time_to_e2
1. e2_image
1. e2_rotation
1. e2_scaling
1. e2_is_target
1. e2_is_dyn_mask
1. e2_on_time
1. e2_dyn_mask_time
1. e2_time_to_e3
1. e3_image
1. e3_rotation
1. e3_scaling
1. e3_is_target
1. e3_is_dyn_mask
1. e3_on_time
1. e3_dyn_mask_time
1. experiment_mode
    * determines whether or not the events are presented sequentially or simultaneously.
1. e2_x_pos
1. e2_y_pos
1. e3_x_pos
1. e3_y_pos
1. ask_for_target
    * the type of prompt for the target -- button press, or letter prompt.
1. streaming_on_time [to be implemented]
    * the time in which each character or symbol is displayed in the streaming fixation
1. streaming_off_time [to be implemented]
1. mask_name [to be implemented]
1. mask_linger_time [to be implemented]