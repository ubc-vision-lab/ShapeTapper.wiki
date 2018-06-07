## Attempt at flexibility


From the configuration file, the experiment mode and prompt columns are now used together to determine the mode of each individual trial.

### Goals:

- Have a Scriptable Object asset which can determine the correct columns to read for the configuration file (possibly unnecessary)
- Set up individual objects so they depend only on the configuration file. To this effect:
-- Scenes will be set up for each trial configuration
-- Stimulus will fetch configuration information directly in order to determine its mode of operation

Ultimately, this may mean that the configuration data structure will have to do a lot of assembly, but this may make the most sense. Alternatively, we can have the following `GameObject`s in the scene (names are approximate):

- StimulusManager
- FixationManager
- PromptManager

All of which are parents of their respective scenes. For each trial, the `TrialSetting` will determine the mode of operation.
There will be lots of piping with `event`s to make sure everything works nicely.

## Breakup of objects into types

Preliminary diagram:
![](https://github.com/ubc-vision-lab/ShapeTapper/blob/ShapeTapperFlex/Shape%20Tapper%20UML%20Diagram.png)

It's mostly a backend thing.

### `ExperimentConfig`
A singleton data container for the configuration file. Will parse the file on `Start` and create `TrialConfigs` which hold the relevant data.

## `TrialConfig`
The information required to set up a `Trial`. Builds the `TrialSetting` and `StimulusInfo` data types so that the correct `Fixation`, `Presentable`, `Stimulus`, and possibly `Prompt` for that `Trial`.

### `TrialSetting`
Created while parsing each line in the configuration file (corresponding to one trial), which will determine which objects to create at runtime.

## `Abstract Presentable`
Provides a skeleton for `Stimulus`, `SimultaneousStimulusPresenter` and `SequentialStimulusPresenter`.

## `Stimulus`
A basic `Presentable` type that knows how long to display a stimulus for and how long to turn off for after (inter-stimulus interval)

## `SimultaneousStimulusPresenter` and `SequentialStimulusPresenter`
Contains a set of `Stimul[i]` that can be presented simultaneously or sequentially, depending on the `TrialSetting`

## `Fixation`
The initial visual queue for the beginning of the trial. Can be set to start experiment based on communication or time, or can be absent altogether.

## `Prompt`
A prompt for the user to determine a target at the end of a trial. Can be turned off via configuration.