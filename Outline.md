# Outline

A project to make it easy to convert various engineering type 3d file formats to X3D using OpenCascade.

## Strategy

T. Paviot's pythonocc includes easy to use import of these file formats, and an export to X3D method. So the first approach is simply to make this available on the web, using a docker image which has all the necessary dependencies, including pythonocc which in turn requires the c++ OpenCascade library.

There may be ways to improve on the existing export as a secondary goal.

OpenCascade itself has a VRML module which seems like the best option for a high quality export.

## Existing resources

https://www.opencascade.com/doc/occt-7.4.0/refman/html/toolkit_tkvrml.html : occ vrml

https://github.com/tpaviot/pythonocc-binderhub/blob/master/Dockerfile#L1: how to build occ and pythonocc

https://mybinder.org/v2/gh/tpaviot/pythonocc-binderhub/master : jupyter with pythonocc

https://github.com/tpaviot/pythonocc-core

https://senties-martinelli.com/software/cad-viewer

https://discourse.jupyter.org/t/how-to-transform-a-jupyter-notebook-into-a-webapp/758/6





