# Motivation

I often have to copy things on the command line when working on my dev environment (Windows cmd prompt + WSL). Having to remember the exact paths to files let alone what is in the 
directories that I am trying to copy to and from takes up too much of my brain power. I wanted to build something that would take a lot of the thinking out of it. I would like this
to be portable to Linux, Windows, and macOS.


## Features to include 

1. Set `src` and `dest` directories

Similar to git I would like to **set** directory paths that I will frequently use. This could be a list of `src` and `dest` directories or a list of directories in general to pick my
`src` and `dest` directories. 

This will check if the inputted directory exists or not. If not it will error and do nothing.

2. List files in `src/dest`
3. Difference if file exists in `src` AND `dest`.

This would prompt the user to overwrite if they exist in both. Only overwriting if the user wants to, otherwise add a version number.
  
5. Show `src` and `dest`
6. Remote

The idea for this option is to use ssh or scp to copy files too and from. This would require a config file that sets your remote machine
