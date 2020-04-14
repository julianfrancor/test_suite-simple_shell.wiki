# Shell Style Guide - 
This is a style guide to explain how to add contributions to this repository, an unified the convention on how files show be named, saved, formatted and described.

## Table of contents

 - Filename.
 - Saving guidelines.
 - How to edit and create your own test

## Filename

You should follow the next convention:

    <#ofthetaskyouaretesting>-<title>.bash
  
 1. `<#ofthetaskyouaretesting>` is the number of the task you are testing of [Holberberton School - Simple_Shell project](https://intranet.hbtn.io/projects/235)  This number should be of two digits `(01, 02, ..., 11, 15, 18)`.
 
 2. `-<title>` is the name of the feature you are testing, for example, if you are testing that the Shell can handle the comments #, just type something that according to that.
 
 ## Saving guidelines
 
Save the file of the test you have created into the corresponding folder for that task, the folders are numbered form `00 to 18` according to the Simple_Shell project tasks.

## How to edit and create your own test

According to the example [example](https://github.com/holbertonschool/0x15.c/blob/master/01_simple_shell_0.1/bin_ls) given in the Simple Shell project, the test is a bash executable that has a structure as follows:

 1. Add the Shebang.
 2. The comment describing what are you testing.
 3. The command that is going to be tested.
 4. Then remove temporary files created.
 5. Create a pseudo-random file Run the command.
 6. Let the program sleep for a few seconds Check for the matching or unmatching.
 7. Display the results, print_ok TEST_PASSED or print_ok TEST_FAILED Remove the temporary file created in step 5.

## Authors

Cohort_11 - Holberton School (Med/COL)