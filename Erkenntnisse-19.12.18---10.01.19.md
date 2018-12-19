- HoloViews extension: conda install -c pyviz/label/dev holoviews
- Folgende Äquivalenz gilt:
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