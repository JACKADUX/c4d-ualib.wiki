# AdvanceUserArea
First, you need to initialize the AdvanceUserArea Object
```python

""" 
It is recommended to refer to the plugin listed in "..\test\test_jack_000_basic creat.py" file, 
which provides instructions on how to add all the basic items.
"""
import c4d
import os
import sys
import importlib

import ualib
from ualib.core import *   # import objects.


class G4D_Test_MainDlg(c4d.gui.GeDialog):

    ID_GROUP_NONE = 1000
    ID_UA = 2000

    def __init__(self):
	# Initialize an AdvanceUserArea object, GeUserArea is one of its properties.
        self.AUA = AdvanceUserArea()
        # Create a rectangle object and set its position and size.
        item = RectItem(position=Vector(10), size=Vector(300,200))
        # Change the "moveable" property to True so that we can drag this object.
        item.prop["moveable"] = True
        # Insert the current object as a child of the root object.
        item.insert_under(self.AUA)



    def CreateLayout(self):
        self.SetTitle("ualib TEST")
        if self.GroupBegin(self.ID_GROUP_NONE, c4d.BFH_SCALEFIT| c4d.BFV_SCALEFIT, cols=1, rows=0, title="", groupflags=0, initw=0, inith=0):
            self.GroupBorderSpace(10, 5, 10, 10)
            # Standard method for adding a GeUserArea. First, add the area.
            self.AddUserArea(self.ID_UA, c4d.BFH_SCALEFIT| c4d.BFV_SCALEFIT, initw=0, inith=0)
            # Then specify the GeUserArea object to be drawn in this area, which is self.AUA.ua in this case.
            self.AttachUserArea( self.AUA.ua, self.ID_UA)
		    
        self.GroupEnd()
        return True

if __name__ == '__main__':
    dialog = G4D_Test_MainDlg()
    dialog.Open(c4d.DLG_TYPE_ASYNC, pluginid=0, xpos=-2, ypos=-2, defaultw=800, defaulth=800, subid=0)

```

After running the script, we should be able to see a rectangular box in the screen window, and we can drag it. Adding all other objects follows a similar format.