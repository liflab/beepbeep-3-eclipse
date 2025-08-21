Using and extending BeepBeep in Eclipse
=======================================

This repository includes an [Ant](https://ant.apache.org/) script that creates
the necessary folders to use [BeepBeep](https://liflab.github.io/beepbeep-3) and
its palettes in [Eclipse](https://eclipse.org).

Prerequisites
-------------

- [Apache Ant](https://ant.apache.org/)
- [Eclipse](https://eclipse.org)

How to use
----------

1. Create a folder on your local computer (say `BeepBeepWorkspace`).
2. In this folder, clone this repository or download the Ant `build.xml` it
   contains.
2. At the command line, type `ant`. This will clone the appropriate
   repositories, download their external dependencies, and generate the
   `.classpath` and `.project` files.
3. Open Eclipse, and select as your workspacae the folder from Step 1.
4. Choose *File*/*Import*/*Existing Projects into Workspace*
5. Select the root folder (i.e. `BeepBeepWorkspace`)
6. Click on *Finish*