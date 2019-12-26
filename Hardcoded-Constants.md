## Modbus.h

Note: some defines may start with *MB_* in pre-3.1.0 versions

```#define MODBUS_GLOBAL_REGS```

If defined Modbus registers set and callbacks are shared for all ModbusIP and/or ModbusRTU instances. If not defined each object holds own set of registers and callbacks.

```#define MODBUS_MAX_REGS     32```

Limit total count of registers to be created. If ```MODBUS_MAX_REGS``` were created next calls of addHreg/addCoil/.. will return false andnew register will not be added.

If ```MODBUS_MAX_REG``` not defined count of registers is only limited by avalable memory.

```#define MODBUS_MAX_FRAME   253```

Modbus max frame size to be processed.

## Modbus_ESP8266.h

```#define MODBUSIP_PORT 	  502```

Default Modbus server port

```#define MODBUSIP_MAXFRAME 200```

```#define MODBUSIP_TIMEOUT 1000```

ModbusIP transaction timeout. If no responce received from server within ```MODBUSIP_TIMEOUT``` transaction will be dropped from waiting queue.

```#define MODBUSIP_UNIT	  255```

Default Modbus IP Unit ID

```#define MODBUSIP_MAX_TRANSACIONS 16```

Maximum simultanious transactions.

```#define MODBUSIP_MAX_CLIENTS	  4```

Maximum client or server connections. Limited to 4 by ESP8266 SDK/hardware.

```#define MODBUSIP_ADD_REG```

If defined non-existing registers will be added during ```pullHreg/pullCoil/..``` ModbusIP calls.

```#define MODBUSIP_UNIQUE_CLIENTS```

```#define MODBUSIP_MAX_READMS 100```

## ModbusRTU.h

```#define MODBUSRTU_BROADCAST 0``

```#define MODBUSRTU_RESERVE 248```

```#define MODBUSRTU_SERIAL_BUFFER 256```

```#define MODBUSRTU_MAX_TIME 10```

```#define MODBUSRTU_TIMEOUT 1000```

```#define MODBUSRTU_ADD_REG```