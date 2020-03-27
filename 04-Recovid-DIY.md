# Introduction

It is not clear if this type of device is of any use in a Hospital.
~~No sensors, so no clinically usable data at this time.~~

# Medical requirements
TODO

# Requirements for use in low-tech case

* motor : wiper motor
* power source 230v - 12v
* car battery for security
* rasberry pi for control board
* standard computer screen / monitor (problem with power is on battery) (simple LCD screen ?)
* limited specific components only a good pressur sensor
* specific shutwdown managment (230v to battery source)
* car solenoid valve or custom valve
* simple filter TODO


# Idea

![recovid-diy](/images/ventilation_low_tech_v3.svg)![ventilation low tech v3](https://raw.githubusercontent.com/Recovid/Documentation/master/images/ventilation_low_tech_v3.svg?sanitize=true)

error on the drawing :  « PEP bullage» is only between t4 and t5.  

# Problems
for a security pressur of 80mmHg we need 86,3cm of Glycerin
## Solution 1
gravity safety valve
Material :
* un joint à clapet de 18mm de diamètre
* une pièce métalique percé d'un orifice de diamètre 8mm
* une masse métalique (acier) cylindrique de 18mm de diamètre et de 28mm de haut
* deux pièces découpés au laser ou usinées classiquement
## Solution 2
même montage avec un ressort en remplacement de la masse métalique. Il faudrat calibrer le ressort. Design à venir

# Notes
1 mmHg = 1,36 cmH2O = 1,08 cmGlycerin
glycerin density 1,26 [Reach information of Glycerin](https://www.carlroth.com/medias/SDB-3783-FR-FR.pdf?context=bWFzdGVyfHNlY3VyaXR5RGF0YXNoZWV0c3wyNDA3MjN8YXBwbGljYXRpb24vcGRmfHNlY3VyaXR5RGF0YXNoZWV0cy9oNjMvaDFhLzg5NDgyNzgzNjIxNDIucGRmfDg4OGYwOGJiZjg5NWQ0YTNkYjc0N2NmMmIzNWU1ZjlkMDVhYmM0MDZjMjczYmZiYTA2MzNjMDI3NGFlZjAxNGU)
