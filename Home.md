Welcome to the saildrone_mission_tools wiki!


Here I've collected some tools that can be useful in real-time for mission management, and for quick data analysis. 

Some of the things included in this repository: 
- retrieving latest position of gliders Franklin and 1091. [[Link|Retrieving-glider-positions]]
- downloading the latest (generic) saildrone data. [[Link|Downloading saildrone data]]
- predicting JASON-3 satellite overpass times at a location. [[Link|Predicting JASON‐3 overpass times]]
- comparing saildrone and buoy observations. [[Link|Buoy comparison]]
- plotting real-time aircraft reconnaissance track with dropsondes and saildrone positions. [[Link|Real time aircraft reconnaissance]]
- creating a list of dropsondes dropped by aircraft recon in the vicinity of saildrones. [[Link|Aircraft dropsondes in range]]
- creating PDFs with NHC 7-day outlooks, forecasted tracks, and historical TS-wind radii. [[Link|Tropical system outlooks]]

The data folders are laid out as follows:
- **bash** contains some `.sh` scripts that automate these workflows (should work in bash)
- **configs** contains the python environment that can support the scripts and the overall configuration file
- **scripts** contains the individual python scripts
- **util** contains custom functions

To get everything working for the *first* time:
- create the python environment (this uses conda)
```
conda update --all
conda env create -f configs/environment.yml
conda activate sd_mission_tools

cd util
pwd (Linux/Mac) (to return the path to the directory, e.g., /Users/..../util)
conda develop /Users/..../util (insert path from previous line)
```

This should set everything up for the python environment. 

After this setup step, you just need to activate the created environment before using any of the scripts:
```
conda activate sd_mission_tools
```


Individual functionality is described in more detail on separate wiki pages.



