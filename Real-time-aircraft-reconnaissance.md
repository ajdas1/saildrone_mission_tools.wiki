```
./bash/download_plot_latest_aircraft-recon.sh
```
OR
```
python ../scripts/download_latest_saildrone_data.py
python ../scripts/download_aircraft_recon_data.py
python ../scripts/process_aircraft_recon_data.py

python ../scripts/plot_aircraft_recon_missions.py
```

This set can be run **during** a recon flight - at that point, the limiting information would be the lagging saildrone data. Or **after** a recon flight, to get the whole picture.

In order for things to run as expected, you will also need to set some switches in `./configs/config.yml` 

**1. Saildrone data download defaults**:
- _1.1_: `download_saildrone_data: True`
- _1.2_: `download_saildrone_data_path: data/saildrone`
- _1.3_: `all_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`
- _1.4_: `update_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`

This step will run whenever _1.1_ is set to `True`, but not if it is set to `False`. It will download all the saildrones listed in _1.4_ to the directory specified in _1.2_. You should always have at least two saildrones listed in _1.4_ - the process is very fast. 

A note of caution -- the data is downloaded from the public NOAA PMEL ERDDAP, so it is updated only every 30 minutes or so, and it provides the data at the frequency it is displayed on the Saildrone Portal. If in real-time, the data contains gaps, those gaps will not be filled in with later downloads.

If a file is not present, it will leave a message at the prompt.


**2. Saildrone data download defaults**:
- _2.1_: `download_aircraft_recon: True`
- _2.2_: `plot_aircraft_recon: True`
- _2.3_: `download_recon_flight_data_path: data/recon/aircraft`
- _2.4_: `download_recon_dropsonde_data_path: data/recon/dropsonde`
- _2.5_: `aircraft_recon_figure_path: figures/aircraft_recon`
- _2.6_: `aircraft_recon_hours_back: 72`

This step will run whenever _2.1_ (for download) and _2.2_ (for plotting) are set to `True`, but not if set to `False`. It will download the recon flight-level data and dropsonde data and store them inside _2.3_ and _2.4_, respectively. It will only look back _2.6_ hours back from the current time -- you can get a whole historical record if you set this number to something very large -- but it might take some time.
The figures will be stored in _2.5_.

Example output:
- saildrone locations are marked with stars
- dropsonde locations are marked with circles
- wind barbs show winds every 10 minutes
- colors represent time

![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/IDALIA_NOAA9_2023-08-27.png)


