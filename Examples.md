## Testing Nordic BLE binaries
Nordic uses supervisor calls to perform configuration operations on the BLE stack. To execute `argXtract` against the example Nordic BLE binary, use the following command from the project root folder:
`python start.py -f examples/nordic_ble/nordic_ble.bin -M s -v nordic_ble`

The output will be in the `output` folder. The name will be the SHA256 hash of the `nordic_ble.bin`. The expected output is provided in `examples/nordic_ble/nordic_ble_output.json`. 

#### Additional tests
Only four Nordic BLE API calls are "enabled" by default. The `argxtract/resources/vendor/nordic_ble/args/` folder contains many other API calls that you can test for. To "enable" testing against them, simply rename the files from `.jsonx` to `.json`. Similarly, to "disable" the checking of any API call, rename the associated argument definition file to anything other than `*.json`.

## Testing Nordic ANT binaries
Supervisor calls are also used by Nordic for its ANT stack. To execute `argXtract` against the example Nordic ANT binary, use the following command from the project root folder:
`python start.py -f examples/nordic_ant/nordic_ant.bin -M s -v nordic_ant`

The expected output is provided in `examples/nordic_ant/nordic_ant_output.json`.

## Testing ST BlueNRG (BLE) binaries
ST uses normal functions for its configuration operations. To execute `argXtract` against the example ST BLE binary, use the following command from the project root folder:
`python start.py -f examples/st_ble/st_ble.bin -M f -v stm`

_Note the different **M**ode used in this command_

Because this test requires identifying one function out of several hundred, it will take a lot longer than for the Nordic tests. 

The expected output is provided in `examples/st_ble/st_ble_output.json`. 
