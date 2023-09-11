```
./bash/process_nhc_outlook_areas.sh
```
OR
```
python ../scripts/download_atcf_hurricane_data.py
python ../scripts/process_atcf_hurricane_data.py

python ../scripts/download_atcf_current_systems_data.py
python ../scripts/process_atcf_current_systems_data.py

python ../scripts/download_latest_saildrone_data.py
python ../scripts/plot_nhc_outlook_areas.py
python ../scripts/create_nhc_outlook_areas_pdf_summary.py
```

In order for things to run as expected, you will also need to set some switches in `./configs/config.yml` 

**1. Saildrone data download defaults**:
- _1.1_: `download_saildrone_data: True`
- _1.2_: `download_saildrone_data_path: data/saildrone`
- _1.3_: `all_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`
- _1.4_: `update_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`

This step will run whenever _1.1_ is set to `True`, but not if it is set to `False`. It will download all the saildrones listed in _1.4_ to the directory specified in _1.2_. You should always have at least two saildrones listed in _1.4_ - the process is very fast. 

A note of caution -- the data is downloaded from the public NOAA PMEL ERDDAP, so it is updated only every 30 minutes or so, and it provides the data at the frequency it is displayed on the Saildrone Portal. If in real-time, the data contains gaps, those gaps will not be filled in with later downloads.

If a file is not present, it will leave a message at the prompt.

Example output:

![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/download_saildrone_output.png)

