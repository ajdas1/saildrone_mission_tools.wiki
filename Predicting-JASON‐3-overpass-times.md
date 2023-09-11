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

1. Data download defaults:
- 1.1: `download_jason3_data: False (or True)`
- 1.2: `download_jason3_data_path: data/satellite/jason3`
- 1.3: `jason_number_most_recent_cycles_to_download: 4`

This step takes a long time, as it will download a significant amount of data. You might only want to do it once (i.e., set 1.1 to `True` the first time, then to `False` afterward).
It will download the number of cycles defined by 1.3 (default is 4, so it has 3 intervals to establish the return time from) and save the swath data to the location 1.2