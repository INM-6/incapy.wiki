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