Welcome to the py-config wiki!

# Usage

Create your configuration class, extending config_guiosoft.ConfigClass

``` python
from config_guiosoft import ConfigClass
from datetime import datetime, time

class Config(ConfigClass):
  STRING_CONF = "DEFAULT VALUE"
  INT_CONF = 10
  FLOAT_CONF = 0.0
  BOOL_CONF = False
  DEFAULT_CONF = None
  DATE = date.today()
  DATETIME = datetime.now()
```

When this class is instantiated, it loads values from environment variables with same name.
If undefined, default values will be used.


