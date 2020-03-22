
Result code type *Modbus::ResultCode*

|Value|Hex|Definition|Decription|
|---|---|---|---|
|Modbus::EX_SUCCESS|0x00|Custom|No error|
|Modbus::EX_ILLEGAL_FUNCTION|0x01|Modbus|Function Code not Supported|
|Modbus::EX_ILLEGAL_ADDRESS|0x02|Modbus|Output Address not exists|
|Modbus::EX_ILLEGAL_VALUE|0x03|Modbus|Output Value not in Range|
|Modbus::EX_SLAVE_FAILURE|0x04|Modbus|Slave or Master Device Fails to process request
|Modbus::EX_ACKNOWLEDGE|0x05|Modbus|Not used|
|Modbus::EX_SLAVE_DEVICE_BUSY|0x06|Modbus|Not used|
|Modbus::EX_MEMORY_PARITY_ERROR|0x08|Modbus|Not used|
|Modbus::EX_PATH_UNAVAILABLE|0x0A|Modbus|Not used|
|Modbus::EX_DEVICE_FAILED_TO_RESPOND|0x0B|Modbus|Not used|
|Modbus::EX_GENERAL_FAILURE|0xE1|Custom|Unexpected master error|
|Modbus::EX_DATA_MISMACH|0xE2|Custom|Inpud data size mismach|
|Modbus::EX_UNEXPECTED_RESPONSE|0xE3|Custom|Returned result doesn't mach transaction|
|Modbus::EX_TIMEOUT|0xE4|Custom|Operation not finished within reasonable time|
|Modbus::EX_CONNECTION_LOST|0xE5|Custom|Connection with device lost|
|Modbus::EX_CANCEL|0xE6|Custom|Transaction/request canceled|
