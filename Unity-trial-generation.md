# Image generation

In Unity, scenes are generated with configuration information, as follows: (Note: pre-formatted code is not the actual variable name, but written here for brevity)

1. Up to three events are in each trial, with the following information
    - `x` and `y` position, as a percentage, with 0 being the bottom left corner (calculations below)
    - `rotation`, in degrees, counterclockwise
    - `scale_factor`, as a percentage of the screen height
2. The image size is computed as follows:
    - the images are scaled along the diagonal:
      `img_diagonal = scale_factor * 100 / screen_height`
3. Each image position is computed using the following formula (brace yourself)
    1. Compute the region of allowable spaces for the centre of `image[i]` (rough notation I know sorry):
        - `image_space[i] = [0, screen_{width,height} - img_diagonal - border]`
        - `border = <unity hard coded border> * screen_dpi / (2 * Camera.main.orthographicSize)`
        - as of the current iteration of ShapeTapper (2017-11-10), the hard coded border is 1" (this will probably be an issue for large-screened devices
