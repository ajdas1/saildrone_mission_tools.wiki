```
./bash/download_predict_jason_path.sh
```
OR
```
python ./scripts/download_jason_data.py
python ./scripts/preprocess_jason_data.py
python ./scripts/predict_jason_altimeter_return_times.py
```

In order for things to run as expected, you will also need to set some switches in `./configs/config.yml` 

**1. Data download defaults**:
- _1.1_: `download_jason3_data: False (or True)`
- _1.2_: `download_jason3_data_path: data/satellite/jason3`
- _1.3_: `jason_number_most_recent_cycles_to_download: 4`

This step takes a long time, as it will download a significant amount of data. You might only want to do it once (i.e., set _1.1_ to `True` the first time, then to `False` afterward).
It will download the number of cycles defined by _1.3_ (default is 4, so it has 3 intervals to establish the return time from) and save the swath data to the location _1.2_

**2. Data preprocessing defaults**:

This step is relatively fast, and only extracts latitude and longitude position, so the data does not take up too much space. It will run by default whenever _1.1_ is set to `True`.

**3. Predicting return times defaults**:
- _3.1_: `jason_predict_overpass_at_location: True (or False)`
- _3.2_: `jason_predicted_point_lon: -63.5`
- _3.3_: `jason_predicted_point_lat: 27.5`
- _3.4_: `jason_number_of_future_overpasses: 10`

This step will run if _3.1_ is set to `True`. It will predict the next _3.4_ overpasses (after the current time) at the location (lon, lat): (_3.2_, _3.3_).

Example output:

![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/fig_jason_overpass_output.png)