**Dependencies**

Pillow and tkinter required.

To install Pillow:

_pip install pillow_

tkinter should be included in the windows installation of Python 3+.

**_hexholes_cmd.py_ runs from the commandline without UI with the following MANDATORY arguments:**

* -p1 (probability 1, 0.0 < p1 < 1.0)
* -p2 (probability 2, 0.0 < p2 < 1.0)
* -p3 (probability 3, 0.0 < p3 < 1.0)
* -full_p (probability of cell turning from full to onlyA/B, 0.0 < full_p < 1.0)
* -only_p (probability of cell turning from onlyA/B to empty, 0.0 < only_p < 1.0)
* -gridsize (grid is gridsize*gridsize large, gridsize > 0)

**_hexholes_gui.py_ runs the UI version without any command line arguments.**
