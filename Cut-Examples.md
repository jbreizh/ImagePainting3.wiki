## Introduction

For the examples, i choose white for color and 1 pixel cut for both vertical and horizontal apply to this picture :

[[/images/CutExemples/CutExemples01.jpeg|CutExemples01]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ] 

## Regular Cut

* **Vertical Cut XXXX ?** [x] draw vertical columns in the bitmap : black columns for off and colored columns for color.

* **Horizontal Cut XXXX ?** [x] draw horizontal rows in the bitmap : black rows for off and colored rows for color.

Simple !!! In theory, but in reality this 4 options gives :

* **6 genuine combinations :** VcutOff ; VcutColor ; HcutOff ; HcutColor ; VcutOff+HcutOff and VcutColor+HcutColor

* **2 conflict combinations :** VcutOff+HcutColor and VcutColor+HcutOff (Who won when the cut line cross ?)

So i have take a decision (as it was simpler) : **Hcut always win over Vcut**.

### Vertical Cut Off

[[/images/CutExemples/CutExemples02.jpeg|CutExemples02]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ]

### Vertical Cut Color

[[/images/CutExemples/CutExemples03.jpeg|CutExemples03]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ]

### Horizontal Cut Off

[[/images/CutExemples/CutExemples04.jpeg|CutExemples04]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ]

### Horizontal Cut Color

[[/images/CutExemples/CutExemples05.jpeg|CutExemples05]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [ ]

### Vertical Cut Off + Horizontal Cut Off

[[/images/CutExemples/CutExemples06.jpeg|CutExemples06]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ] 

### Vertical Cut Off + Horizontal Cut Color (conflict)

[[/images/CutExemples/CutExemples07.jpeg|CutExemples07]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [ ] 

### Vertical Cut Color + Horizontal Cut Off (conflict)

[[/images/CutExemples/CutExemples08.jpeg|CutExemples08]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [ ] 

### Vertical Cut Color + Horizontal Cut Color

[[/images/CutExemples/CutExemples09.jpeg|CutExemples09]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [ ] 

## Alternate Cut

* **Alternate ?** [x] shift the horizontal cut during the vertical cut.

With the 8 previous combinations, alternate gives :

* **4 modified combinations :** HcutOff ; HcutColor ; VcutOff+HcutColor ; VcutColor+HcutOff

* **4 unmodified combinations :** VcutOff ; VcutColor ; VcutOff+HcutOff ; VcutColor+HcutColor (No Hcut or solid column during Vcut)

It's hard to explain so look carefully the examples.

### Vertical Cut Off (unmodified)

[[/images/CutExemples/CutExemples02.jpeg|CutExemples02]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [x]

### Vertical Cut Color (unmodified)

[[/images/CutExemples/CutExemples03.jpeg|CutExemples03]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [x]

### Horizontal Cut Off

[[/images/CutExemples/CutExemples10.jpeg|CutExemples10]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [x]

### Horizontal Cut Color

[[/images/CutExemples/CutExemples11.jpeg|CutExemples11]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [x]

### Vertical Cut Off + Horizontal Cut Off (unmodified)

[[/images/CutExemples/CutExemples06.jpeg|CutExemples06]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [x] 

### Vertical Cut Off + Horizontal Cut Color

[[/images/CutExemples/CutExemples12.jpeg|CutExemples12]]

* **Vertical Cut Off ?** [x]
* **Vertical Cut Color ?** [ ]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [x] 

### Vertical Cut Color + Horizontal Cut Off

[[/images/CutExemples/CutExemples13.jpeg|CutExemples13]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [x]
* **Horizontal Cut Color ?** [ ]
* **Alternate ?** [x] 

### Vertical Cut Color + Horizontal Cut Color (unmodified)

[[/images/CutExemples/CutExemples09.jpeg|CutExemples09]]

* **Vertical Cut Off ?** [ ]
* **Vertical Cut Color ?** [x]
* **Horizontal Cut Off ?** [ ]
* **Horizontal Cut Color ?** [x]
* **Alternate ?** [x] 
