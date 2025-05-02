Reprogramming/reloading consists of 2 steps.

1. Register space using Python tools

```
>>> with tio.genspi as spi:
         spi.program_mcs(path_to_the_mcs)
```

2. Housekeeping using Python tools

```
>>> hsk.send(turfio_id, 'eReloadFirmware', data = [0,0,0,0])
```

Note that the TURFIO will not send a response packet because the firmware reloads.