###  Modify dufte style

insert the following before calling `perfplot`:
```python
import matplotlib.pyplot as plt
import dufte

dufte_mod = {
    'font.size': plt.matplotlib.rc_params()['font.size'],
    'axes.spines.left': True,
    'axes.spines.bottom': True,
    'axes.ymargin': 0.05,
    'axes.xmargin': 0.01
    }

plt.matplotlib.style.use([dufte.style, dufte_mod])
```


###  Set title
do the following after calling `perfplot`
```python
ax = plt.gca()
ax.set_ylabel(ax.get_title())
ax.set_title('My Title')
```
