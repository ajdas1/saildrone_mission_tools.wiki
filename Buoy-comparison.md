```
./bash/download_compare_buoy_saildrone_data.sh
```
OR
```
python ../scripts/download_latest_buoy_data.py
python ../scripts/download_latest_saildrone_data.py

python ../scripts/compare_buoy_saildrone.py
```

In order for things to run as expected, you will also need to set some switches in `./configs/config.yml` 

**1. Downloading buoy data defaults **:
- _1.1_: `download_buoy_data: False`
- _1.2_: `download_buoy_data_path: data/buoy`
- _1.3_: `buoys: 41002, 41043, 41049, 41052, 42099`

This step will run whenever _1.1_ is set to `True`, but not if it is set to `False`. It will download the data from buoys specified in _1.3_ (should be more than one; this is fast and takes very little space). The data is saved in _1.2_. It will download the data for the current year.

**2. Saildrone data download defaults**:
- _2.1_: `download_saildrone_data: True`
- _2.2_: `download_saildrone_data_path: data/saildrone`
- _2.3_: `all_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`
- _2.4_: `update_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`

This step will run whenever _2.1_ is set to `True`, but not if it is set to `False`. It will download all the saildrones listed in _2.4_ to the directory specified in _2.2_. You should always have at least two saildrones listed in _2.4_ - the process is very fast. 

A note of caution -- the data is downloaded from the public NOAA PMEL ERDDAP, so it is updated only every 30 minutes or so, and it provides the data at the frequency it is displayed on the Saildrone Portal. If in real-time, the data contains gaps, those gaps will not be filled in with later downloads.

