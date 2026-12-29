---
title: Vibrance
icon: octicons/sun-16
description: Configure Nvidia Digital Vibrance intensity using nvibrant command-line
  arguments to set saturation levels across specific physical ports and display configurations.
tags:
- Documentation
- Quickstart
- Vibrance
---

## Intensity

Vibrance levels are numbers from -1024 to 1023 that determines the intensity of the effect - zero being the default at boot, -1024 grayscale, and 1023 max saturation (200%).

## Usage

Values are passed as arguments to the `nvibrant` binary, matching the _order of physical ports_ the nvidia driver reports (may differ from the video server):

```sh
$ nvibrant 512 1023

● Set vibrance ( 512) • <monitor name> (HDMI-0)
● Set vibrance (1023) • <monitor name> (DP-0)
● Set vibrance (   0) • None (DP-1)
...
```

You may only have monitors at the later ports[^disconnected], in which case use as:

[^disconnected]: `None` means the output is disconnected and is skipped.

```sh
$ nvibrant 0 0 0 1023

● Set vibrance (   0) • None (DP-1)
● Set vibrance (   0) • None (DP-2)
● Set vibrance (   0) • None (DP-3)
● Set vibrance (1023) • <monitor name> (DP-0)
● Set vibrance (   0) • None (DP-5)
```

If a value is not passed for the Nth output, nvibrant defaults to zero, even if connected.

!!! tip "Tip"
    When no arguments are passed, it will effectively clear the vibrance for all outputs.
