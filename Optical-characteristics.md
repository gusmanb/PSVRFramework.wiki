**Warning**, these have been calculated using a test pattern and some shader tools, so may be inacurate. Also K1 and K2 are taken from DK1, as we don't know screen to lens distance nor distortion factors and these affect the projection is not possible to get the exact values empirically, but these values yield a perfect barrel distortion (check [issue #27](https://github.com/gusmanb/PSVRFramework/issues/27) for more info).

- Lens to lens distance: 63.1mm
- Lens center to viewer baseline: 39.48mm
- Screen to lens distance: 35.4mm
- Distortion factors (K1 & K2): 0.22 / 0.24

Chromatic aberration factors (scales, 0 is the lens center):

* Red   -> Vertical: 1.0, Horizontal: 1.0
* Green -> Vertical: 1.0078, Horizontal: 1.0091
* Blue  -> Vertical: 1.0192, Horizontal: 1.0224


If someone tears down an unit and measures the screen to lens distance we can achieve 100% accurate settings.