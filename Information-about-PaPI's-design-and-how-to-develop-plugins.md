# Introduction

PaPI stands for Plugin based Process Interaction.

The idea of PaPI was to create a program which can visualize data from external processes by using a plugin based architecture. The main development reason for PaPI was to replace QRtaiLab.

PaPI's architecture should try to utilize the power of multi-processor systems by using more than just one core.
While the choice of using Python as programming language leads to a slightly slower execution speed, it allows a fast and ease development of new plugins.

# Architecture
We divided PaPI in three main parts: 
* PaPI Core
* PaPI GUI
* Plugin processes
![](https://github.com/TUB-Control/PaPI/blob/media/PaPIStructureWithArrows.png)