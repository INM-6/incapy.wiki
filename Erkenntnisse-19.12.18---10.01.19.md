- HoloViews extension: conda install -c pyviz/label/dev holoviews
- Folgende Äquivalenz gilt (Anzeigen von Plots):
```
def f():
    curve = hv.Curve((xs, ys))
    return curve
f()
```

<==>

```
curve = hv.Curve((xs, ys))
curve
```

- http://holoviews.org/reference/apps/bokeh/selection_stream.html
- http://holoviews.org/reference/streams/bokeh/Selection1D_tap.html#bokeh-gallery-selection1d-tap
- http://holoviews.org/user_guide/Responding_to_Events.html

JavaScript Error: window.pyviz.plot_index is undefined
 => conda install -c pyviz holoviews

[HoloViews](files/HoloViewsTest.ipynb "HoloViews")