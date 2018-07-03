# Welcome

Welcome to the Hollywood-Classes instruction pages!  See the index sidebar to look up the classes or keep reading for an introduction.

## Introduction to Class Table Conventions

* Fields with underscores are considered read-only or private.
* The _v member contains all inheritable functions and is known as the VTable.
* Members of the root table of each class are considered "static" which means that the contents of the class need not to be passed as a self parameter.
* The name of the class is reserved in the global space to hold the static interface table.
* The constructor should be called _New but may take variable number of parameters.