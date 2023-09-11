```
./bash/download_process_aircraft_dropsonde_saildrone.sh
```
OR
```
python ../scripts/download_aircraft_recon_dropsonde_full.py
python ../scripts/download_latest_saildrone_data.py

python ../scripts/identify_dropsondes_in_range_of_saildrone.py
```

In order for things to run as expected, you will also need to set some switches in `./configs/config.yml` 

**1. Saildrone data download defaults**:
- _1.1_: `download_saildrone_data: True`
- _1.2_: `download_saildrone_data_path: data/saildrone`
- _1.3_: `all_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`
- _1.4_: `update_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`

This step will run whenever _1.1_ is set to `True`, but not if it is set to `False`. It will download all the saildrones listed in _1.4_ to the directory specified in _1.2_. You should always have at least two saildrones listed in _1.4_ - the process is very fast. 

A note of caution -- the data is downloaded from the public NOAA PMEL ERDDAP, so it is updated only every 30 minutes or so, and it provides the data at the frequency it is displayed on the Saildrone Portal. If in real-time, the data contains gaps, those gaps will not be filled in with later downloads.


**2. Aircraft dropsondes in range defaults **:
- _2.1_: `download_aicraft_recon_dropsonde_full: True`
- _2.2_: `identify_dropsondes_in_range_of_saildrone: True`
- _2.3_: `download_aircraft_recon_dropsonde_data_path: data/recon/dropsonde_full`
- _2.4_: `dropsonde_start_date: 2023-08-01 00:00:00`
- _2.5_: `dropsonde_end_date: 2023-09-01 23:59:59`
- _2.6_: `saildrone_for_dropsonde_comparison: 1031`
- _2.7_: `saildrone_time_tolerance_minutes: 30`
- _2.8_: `saildrone_distance_tolerance_km: 100`

This step will run whenever _2.1_ (download) and _2.2_ (identify) are set to `True`, but not if set to `False`. It will download the full dropsonde data from aircraft recon missions - this is available a day or two after the flight, not in real-time, and store it in _2.3_. It will download all the dropsondes in the time range between _2.4_ and _2.5_, and compare their locations to saildrone _2.6_. The dropsonde needs to be within _2.8_ km from the saildrone _2.6_ within _2.7_ minutes in order to count. 

Example output:
- .csv file with all dropsondes and min and max distances from a given saildrone [here](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/aircraft_recon_dropsonde_summary_1083.csv)
- .csv file with only the dropsondes within a given distance tolerance form a given saildrone [here](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/aircraft_recon_dropsonde_summary_1083_100km.csv)

![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/dropsonde_list_in_range.png)

