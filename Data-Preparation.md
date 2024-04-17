##  Data Preparation  Base Class

Methods:
1) init: Must call save_config
2) load_config: Loads configs saved in --save_loc where the processed data and the config file are saved
3) save_config: Saves configs in --save_loc. If --save_loc already exists, it loads the saved configs and asserts that configs with which the prep object is instantiated is the same as the saved configs. If not, raise an error !
4) save_data: Whenever called, it should first call save_config before it saves any data


##  Data Preparation  Configuration File
--save_loc: Path to folder in which data and json configs of the prep object are saved


##  Registered Data Preparation Tool

### XYZ Parser