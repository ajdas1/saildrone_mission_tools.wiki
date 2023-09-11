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

**1. Downloading historic NHC data from ATCF and preprocessing wind radii defaults **:
- _1.1_: `download_nhc_atcf_data: False`
- _1.2_: `download_nhc_atcf_data_path: data/hurricane_forecasts`
- _1.3_: `atcf_start_year: 2002`
- _1.4_: `atcf_end_year: 2023`
- _1.5_: `preprocess_atcf_wind_radii: False`

This step will run whenever _1.1_ is set to `True`, but not if it is set to `False`. It will download the historical best track data from years _1.3_ to _1.4_ and store it in _1.2_. The reason the default years were chosen is because the wind radii data has been quality controlled in this time range. Before 2002, the wind radii data is very difficult to work with and inconsistent. The wind radii preprocessing will run if _1.5_ is set to `True`. 

This step also only needs to be run once, since it is looking at the historical record.


**2. Downloading NHC best track and forecast for current storm systems in the Atlantic defaults**:
- _2.1_: `download_nhc_invest_data: True`
- _2.2_: `download_nhc_storm_data: True`
- _2.3_: `download_nhc_btk_data: True`
- _2.4_: `download_nhc_invest_data_path: data/hurricane_forecasts/invest`
- _2.5_: `download_nhc_storm_data_path: data/hurricane_forecasts/storm`
- _2.6_: `download_nhc_btk_data_path: data/hurricane_forecasts/best_track`

This step is fast and only looks at the latest systems. Depending on how switches are set, it will download invest data (pre-storm, if _2.1_ is `True`), storm forecast data (once a storm is designated, if _2.2_ is `True`), and the storm best track data (if _2.3_ is `True`). The data will be stored in directories _2.4_, _2.5_, and _2.6_, respectively.


**3. Saildrone data download defaults**:
- _3.1_: `download_saildrone_data: True`
- _3.2_: `download_saildrone_data_path: data/saildrone`
- _3.3_: `all_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`
- _3.4_: `update_saildrones: 1031, 1036, 1040, 1041, 1042, 1045, 1057, 1064, 1065, 1068, 1069, 1083`

This step will run whenever _3.1_ is set to `True`, but not if it is set to `False`. It will download all the saildrones listed in _3.4_ to the directory specified in _3.2_. You should always have at least two saildrones listed in _3.4_ - the process is very fast. 

A note of caution -- the data is downloaded from the public NOAA PMEL ERDDAP, so it is updated only every 30 minutes or so, and it provides the data at the frequency it is displayed on the Saildrone Portal. If in real-time, the data contains gaps, those gaps will not be filled in with later downloads.


**4. Plotting NHC outlook and forecast areas defaults**:
- _4.1_: `download_nhc_outlook_data_path: data/hurricane_forecasts/outlooks`
- _4.2_: `outlook_figure_path: nhc_outlook`

This section will download the GIS files for outlooks, and combine them with previous sections to make all the figures that go into the outlook PDF. The default parameters just specify where the data and figures will get stored.


**5. Creating the PDF summary defaults**:
- _5.1_: `summary_outlook_figure_path: latest`
- _5.2_: `summary_pdf_path: nhc_outlook_summary`
- _5.3_: `document_author: Ajda Savarin`
- _5.4_: `summary_figure_colorbar: configs/colorbar.png`
- _5.5_: `clean_up_data_and_figures: True`

This section narrates how the PDF gets compiled (with use of ImageMagick and PDFLatex). _5.1_ narrates where the final processed images will be located - these will not get erased until you run the whole process again. _5.2_ narrates where the final PDF will be located - the name of the fill will correspond to the time of the latest issued outlooks by NHC. _5.3_ will update the author on the PDF, _5.4_ points to the image colorbar (this is static so it is identical for all figures). _5.5_ determines whether the data for current systems, forecasts, and images get erased at the end. It is best to keep this one as `True`, otherwise previous systems' might bleed into the latest outlook.


Example output:
[Full PDF](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/20230911_1441.pdf)

The final result will include three sections:
- current outlooks, storm best tracks and forecasts, plus latest saildrone positions (on map and in text coordinates)
![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/outlook_areas_with_btks_and_fcsts.png)
- for each active system (invest or storm), a slide including a map with best track and forecasted tracks for a set of models, and an intensity time series)
![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/storm01_track.png)
![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/storm01_intensity.png)
- for each outlook area, a map showing the density of 34-kt winds for all storms that initiated in that outlook area; there is a cumulative map, as well as a clickable animation (at the end), which you can access when opening the PDF in Adobe Acrobat Reader. The animation will progress one day at a time, so you can see how many days in advance storms produced 34-kt winds at a given location.
![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/outlook_areas_btks_area2.png)
![](https://github.com/ajdas1/saildrone_mission_tools/blob/main/examples/outlook_areas_btks_area2_day03.png)


