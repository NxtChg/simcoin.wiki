# Configuration

Simcoin settings are stored in the **simcoin.ini** file.

This file is reloaded in about 10-20 seconds after it is modified, so some settings can be changed while the node is running.

## INI Variables

Name                  |  Type   | Default      | Description 
----------------------|---------|--------------|---------------------------------------------
**debug**             | bool    | 0            | Debug mode.
**self**              | string  |              | SIM address of the master account.
**udp.ip**            | string  | 0.0.0.0:7811 | Main UDP address and port.
**node.ip**           | string  | 127.0.0.1:80 | Main HTTP address and port.
**node.open_browser** | bool    | 1            | Open the browser on start-up.
**node.name**         | string  |              | Arbitrary name of the node. Must only contain symbols from ' ' (32) to '~' (126), inclusive.
