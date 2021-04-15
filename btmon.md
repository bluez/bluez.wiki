# btmon

## Synopsis

```shell
btmon [OPTIONS]...
```

## Description

The btmon command provides access to the Bluetooth subsystem monitor infrastructure for reading HCI traces.

## Options

### ```-r, --read <file>```

Read traces in btsnoop format.

### ```-w, --write <file>```

Save traces in btsnoop format.

### ```-a, --analyze <file>```

Analyze traces in btsnoop format. It displays the devices seen in the file with packets by type.

### ```-s, --server <socket>```

Start monitor server socket.

### ```-p, --priority <priority>```

Show only priority or lower for user log.
The possible priority levels are 3(error), 4(warning), 6(information), and 7(debug). Also 'debug' is acceptable priority value to use.
The default priority level is 6(information).

### ```-i, --index <num>```

Show only specified controller. ```hci<num>``` is also acceptable.
This is useful to capture the traces from the specific controller when the multiple controllers are presented.

### ```-d, --tty <tty>```

Read data from TTY.

### ```-B, --tty-speed <rate>```

Set TTY speed. The default speed is 115300

### ```-V, --vendor <compid>```

Set the default company identifier. The company identifier is a unique number assigned by the Bluetooth SIG to a member company and can be found/searched from the Bluetooth SIG page: [company-identifiers](https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/).
For example, Intel is 2 and Realtek is 93.

### ```-M, --mgmt```

Open channel for mgmt events.

### ```-t, --time```

Show a time instead of time offset.

### ```-T, --date```

Show a time and date information instead of time offset.

### ```-S, --sco```

Dump SCO traffic in raw hex format.

### ```-A, --a2dp```

Dump A2DP stream traffic in a raw hex format.

### ```-E, --ellisys [ip]```

Send Ellisys HCI Injection.

### ```-P, --no-pager```

Disable pager usage while reading the log file.

### ```-J  --jlink <device>,[<serialno>],[<interface>],[<speed>]```

Read data from RTT

### ```-R  --rtt [<address>],[<area>],[<name>]```

RTT control block parameters

### ```-C, --columns [width]```

Output width if not a terminal

### ```-c, --color [mode]```

Set output color. The possible mode values are [auto/always/never] and the default value is auto.

### ```-h, --help```

Show help options

## Examples

### Capture the traces from hci0 to hcidump.log file

$ btmon -i hci0 -w hcidump.log

### Open the trace file

$ btmon -r hcidump.log

## References

* See [doc/btsnoop.txt](https://github.com/bluez/bluez/blob/master/doc/btsnoop.txt) for more details about btsnoop format.

