# Python development

## Get version
```
import pysmdev

pysmdev.get_version()
```

## Open handle
```
import pysmdev


smdev_handle = pysmdev.handle()

smdev_handle.open("/dev/sda")

smdev_handle.close()
```

The explicit call to smdev_handle.close() is not required.

## Also see
```
import pysmdev

help(pysmdev)
help(pysmdev.handle)
```

