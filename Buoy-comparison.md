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

