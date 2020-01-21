
Result code type *Modbus::ResultCode*

|Value|Definition|Decription|
|---|---|---|
|Modbus::EX_SUCCESS|Custom|No error|
|Modbus::EX_ILLEGAL_FUNCTION|Modbus|Function Code not Supported|
|Modbus::EX_ILLEGAL_ADDRESS|Modbus|Output Address not exists|
|Modbus::EX_ILLEGAL_VALUE|Modbus|Output Value not in Range|
|Modbus::EX_SLAVE_FAILURE|Modbus|Slave or Master Device Fails to process request
|Modbus::EX_ACKNOWLEDGE|Modbus|Not used|
|Modbus::EX_SLAVE_DEVICE_BUSY|Modbus|Not used|
|Modbus::EX_MEMORY_PARITY_ERROR|Modbus|Not used|
|Modbus::EX_PATH_UNAVAILABLE|Modbus|Not used|
|Modbus::EX_DEVICE_FAILED_TO_RESPOND|Modbus|Not used|
|Modbus::EX_GENERAL_FAILURE|Custom|Unexpected master error|
|Modbus::EX_DATA_MISMACH|Custom|Inpud data size mismach|
|Modbus::EX_UNEXPECTED_RESPONSE|Custom|Returned result doesn't mach transaction|
|Modbus::EX_TIMEOUT|Custom|Operation not finished within reasonable time|
|Modbus::EX_CONNECTION_LOST|Custom|Connection with device lost|
|Modbus::EX_CANCEL|Custom|Transaction/request canceled|
