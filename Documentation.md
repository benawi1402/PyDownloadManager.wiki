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

```