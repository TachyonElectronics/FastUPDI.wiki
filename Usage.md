**NOTE: All arguments (except file names) are CASE SENSITIVE**
## Global options
- `-? [-Operation]` Display global or operation-specific help message
- `-p <port>` Specify port (*Required*)
- `-d <device>` Select device (*Required*)
- `-c <filename>` Specify config file
- `-sb <baudrate>` Specify serial port baudrate (Programmer firmware must be compiled for this baudrate)
- `-b <baudrate>` Specify UPDI baudrate
- `-m` Enable Multi-mode (repeat the same operation until cancelled)

## Operations
#### Operands:
- `<source>` and `<destination>` can be either memory names defined in *config* or direct hex addresses in format `0xHHHHHHHH`
- `<data>` and `<template>` can be either filenames or direct hex data bytes in format `0xHH`
- `[output]` can be an output filename or can be omitted in order to output directly to console
### Read
- Use `-R <source> [output] [options]` to **read** from target and output to file or console
#### Valid options:
- `-f <format>` Specify file format (Default: hex)
- `-om <mode>` Specify output mode:
  - `full` Output entire range
  - `trim-end` trim away blank bytes from end of output
  - `trim-start` trim away blank bytes from start of output
  - `trim-both` trim away blank bytes from start and end of output
  - `skip` Don't output any blank bytes
### Write
- Use `-W <destination> <data> [options]` to **write** to target 
#### Valid options:
- `-f` Specify file format (Default: hex)
- `-em <mode>` (flash only) Specify pre-write erase mode (Default set by config):
  - `none` Don't erase
  - `chip` Chip erase
  - `page` Page erase
- `-av` Auto-verify after writing (if disabled by default in config)
- `-av-no` Don't Auto-verify after writing (if enabled by default in config)
- `-bo <baudrate>` Override UPDI baudrate for this operation. Some memories need extra time between writes, which can be achieved by lowering baudrate
- `-t <type>` Specify memory type: 
  - `ram` (Default)
  - `eeprom`
  - `flash`
### Verify
- Use `-V <source> <template> [options]` to **verify** the target's data against a template
#### Valid options:
- `-f <format>` Specify file format (Default: hex)
### Erase
- Use `-E` for chip **erase**
#### Valid options:
- none
