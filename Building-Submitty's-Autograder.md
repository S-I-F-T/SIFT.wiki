# Building Submitty's Autograder

This file contains information that we have figured out about the Submitty autograder build process, and how we can use it to install just the autograder on a user's computer.

# The big idea

We would like a script able to install an arbitrary version of the Submitty autograder so that the program could use the latest version of the autograder while requiring no programmer interaction.

# What needs to be done

## `grader/CMakeLists.txt`

This file defines the cmake build system for Submitty's autograder. We hope to use this to build the autograder for the user's computer. However, it is not intended to install just the autograder. As such, we need to make several modifications to the script beforehand:

- `__INSTALL__FILLIN_SUBMITTY_INSTALL_DIR__` and `__INSTALL__FILLIN_SUBMITTY_DATA_DIR__`: these are `sed`ed out in the install scripts.

# Requirements

- `tclap`: c++ command line argument library