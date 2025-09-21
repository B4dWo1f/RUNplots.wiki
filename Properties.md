# The properties
<!-- The smallest domain we use is --> 
<!-- ``` -->
<!-- nz = 64 -->
<!-- ny = 140 -->
<!-- nx = 226 -->
<!-- ``` -->
<!-- meaning our model has 226 points from east2west, 140 points from south2north and 64 vertical points from the "surface" to ~14km. -->
<!-- That totals ~2 million points -->
The WRF model provides a number of variables and the library wrf-python already post-processes a bunch of them. For instance the wind variables (10m wind, and wind at every vertical level) are provided in the model coordintates, which is not aligned with north-south and east-west, wrf-python returns the wind in eart-rotated coordinates.

From the model properties we calculate other numbers which are useful for paragliding.


# WRF variables
`extract_wrf.py` function `wrf_vars` returns a dictionary with keys:

| wrf-python var | Name | Description | dims | units | 
| :---: | :---: | --- | :---: | :---: | 
| z | height | model height - [MSL] (mass grid) | (nz,ny,nz) | [m] |
| theta | theta | potential temperature | (nz,ny,nz) | [K] |
| tc | temp | temperature | (nz,ny,nz) | [degC] |
| td | td | dew point temperature | (nz,ny,nz) | [degC] |
| T2 | T2 | TEMP at 2 M | (ny,nz) | [K] |
| td2 | td2 | 2m dew point temperature | (ny,nz) | [degC] |
| SWDOWN | SWDOWN | DOWNWARD SHORT WAVE FLUX AT GROUND SURFACE | (ny,nz) | [W m-2] |
| QVAPOR | QVAPOR | Water vapor mixing ratio | (nz,ny,nz) | [kg kg-1] |
| pressure | pressure | pressure | (nz,ny,nz) | [hPa] |
| slp | slp | sea level pressure | (ny,nz) | [hPa] |
| uvmet10 | uvmet10 | 10m earth rotated u,v | (2,ny,nz) | [m s-1] |
| uvmet10_wspd_wdir | uvmet10_wspd_wdir | 10m earth rotated wspd,wdir | (2,ny,nz) | [m s-1] |
| uvmet | uvmet | earth rotated u,v | (2,nz,ny,nz) | [m s-1] |
| wa | wa | destaggered w-wind component | (nz,ny,nz) | [m s-1] |
| uvmet_wspd_wdir | uvmet_wspd_wdir | earth rotated wspd,wdir | (2,nz,ny,nz) | [m s-1] |
| uvmet_wspd_wdir | uvmet_wspd_wdir | earth rotated wspd,wdir | (2,nz,ny,nz) | [m s-1] |
| PBLH | PBLH | PBL HEIGHT | (ny,nz) | [m] |
| HFX | HFX | UPWARD HEAT FLUX AT THE SURFACE | (ny,nz) | [W m-2] |
| ter | terrain | terrain height | (ny,nz) | [m] |
| lat | XLAT | LATITUDE, SOUTH IS NEGATIVE | (ny,nz) | [degree_north] |
| lon | XLONG | LONGITUDE, WEST IS NEGATIVE | (ny,nz) | [degree_east] |
| low_cloudfrac | cloudfrac | low clouds | (ny,nz) | [%] |
| mid_cloudfrac | cloudfrac | mid clouds | (ny,nz) | [%] |
| high_cloudfrac | cloudfrac | high clouds | (ny,nz) | [%] |
| rh | rh | relative humidity | (nz,ny,nz) | [%] |
| rh2 | rh2 | 2m relative humidity | (ny,nz) | [%] |
| cape_2d | cape_2d | mcape ; mcin ; lcl ; lfc | (4,ny,nz) | [J kg-1 ; J kg-1 ; m ; m] |



# DrJack's variables
`extract_wrf.py` function `drjack_vars` returns a dictionary with keys:
| Variable | inputs | Description | dims | units |
| :---: | --- | --- | :---: | :---: |
| wblmaxmin | (w, heights, terrain, bldepth) | Maximum up/down-draft in the BL | (nz,ny) | [m s-1] |
| wstar | (hfx, bldepth) |  Convective velocity scale | (nz,ny) | [m s-1] |
| hcrit | (wstar, terrain, bldepth, w_crit) | Critical climb height [ASL] | (nz,ny) | [m] |
| zsfclcl | (pressure, tc,td, heights,terrain, bldepth) | Surface-based lifted condensation level height [ASL] | (nz,ny) | [m] |
| zblcl | (qvapor,heights,terrain,bldepth,pressure,tc) | BL-averaged lifted condensation level height [ASL] | (nz,ny) | [m] |
| hglider | (hcrit,zsfclcl,zblcl) | Glider-usable thermal height estimate [ASL] | (nz,ny) | [m] |
| ublavg,vblavg | (u,v, heights, terrain, bldepth) | BL-averaged wind U and V components | (nz,ny) | [m s-1] |
| uvblavg | (ublavg, vblavg) | BL-averaged wind UV stack | (nz,ny) | [m s-1] |
| blwind | (ublavg, vblavg) | BL-averaged wind speed | (nz,ny) | [m s-1] |
| utop,vtop | (u, v, heights, terrain, bldept) | U and V wind components at top of BL | (nz,ny) | [m s-1] |
| uvtop | (utop, vtop) | UV stack wind components at top of BL | (nz,ny) | [m s-1] |
| bltopwind | (utop, vtop) | Wind speed at top of BL | (nz,ny) | [m s-1] |
