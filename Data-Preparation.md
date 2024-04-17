##  Data Preparation  Base Class

Methods:
1) init: it must call save_config
2) load_config: loads configs saved in --save_loc where the processed data and the config file are saved
3) save_config: saves configs in --save_loc. If --save_loc already exists, it loads the saved configs and asserts that configs with which the prep object is instantiated is the same as the saved configs. If not, raise an error !
4) save_data: Whenever called, the first it should call save_config.


##  Data Preparation  Configuration File
--save_loc


##  Registered Data Preparation Tool

### XYZ Parser