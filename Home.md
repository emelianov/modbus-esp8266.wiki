# ModbusRTU and ModbusIP Master Slave Library for ESP8266 ESP32

## Features

* Supported platforms are
  * ESP8266
  * ESP32
* Operates as
  * slave
  * master
* Supports
  * Modbus IP (TCP)
  * Modbus RTU (RS-485)
* Reply exception messages for all supported functions
* Modbus functions supported:
  * 0x01 - Read Coils
  * 0x02 - Read Input Status (Read Discrete Inputs)
  * 0x03 - Read Holding Registers
  * 0x04 - Read Input Registers
  * 0x05 - Write Single Coil
  * 0x06 - Write Single Register
  * 0x0F - Write Multiple Coils
  * 0x10 - Write Multiple Registers
* Callbacks for
  * Master connect (ModbusIP)
  * Master/Slave disconnect (ModbusIP)
  * Read specific Register
  * Write specific Register
  * Slave transaction finish