## Attempt at flexibility


From the configuration file, the experiment mode and prompt columns are now used together to determine the mode of each individual trial.


The end goal is to have a Scriptable Object asset which can determine the correct columns to read for the configuration file so that things _can_ be more flexible (though I feel as though that might be unnecessary at this time.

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