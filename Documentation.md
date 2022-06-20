## Introduction

This documentation is meant to provide an entry point for developers to create features and participate in development.


## Configuration
The ```ConfigManager``` class provides an easy way to access and manipulate the configuration on runtime for the PyDownloadManager.

### Importing the module
```python
from config.ConfigManager import ConfigManager
```

### Loading values
Config values can be accessed as follows:
```python
from config.ConfigManager import ConfigManager

config_manager = ConfigManager()
config = config_manager.get_config()

# The config object will have all available configuration parameters as attributes
print(config.default_memory_limit_per_download)
```

## Writing values
Config values can be written by accessing the ```Config``` instance of the ```ConfigManager```, changing values and then passing the changed ```Config``` object to the ```ConfigManager```
```python
from config.ConfigManager import ConfigManager

config_manager = ConfigManager()
config = config_manager.get_config()

config.default_memory_limit_per_download = 100

config_manager.update(config)
config_manager.persist()
```