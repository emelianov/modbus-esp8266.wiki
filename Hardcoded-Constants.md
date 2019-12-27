Note: some defines may start with **MB_** in pre-3.1.0 versions

## Modbus.h

```c
#define MODBUS_GLOBAL_REGS
```

If defined Modbus registers set and callbacks are shared for all ModbusIP and/or ModbusRTU instances. If not defined each object holds own set of registers and callbacks.

```c
#define MODBUS_MAX_REGS     32
```

Limit total count of registers to be created. If ```MODBUS_MAX_REGS``` were created next calls of addHreg/addCoil/.. will return false andnew register will not be added.

If ```MODBUS_MAX_REG``` not defined count of registers is only limited by avalable memory.

```c
#define MODBUS_MAX_FRAME   253
```

Modbus max frame size to be processed.

## Modbus_ESP8266.h

```c
#define MODBUSIP_PORT 	  502
```

Default Modbus server port

```c
#define MODBUSIP_MAXFRAME 200
```

```c
#define MODBUSIP_TIMEOUT 1000
```

ModbusIP transaction timeout. If no responce received from server within ```MODBUSIP_TIMEOUT``` transaction will be dropped from waiting queue.

```c
#define MODBUSIP_UNIT	  255
```

Default Modbus IP Unit ID

```c
#define MODBUSIP_MAX_TRANSACIONS 16
```

Maximum simultanious transactions.

```c
#define MODBUSIP_MAX_CLIENTS	  4
```

Maximum client or server connections. Limited to 4 by ESP8266 SDK/hardware.

```c
#define MODBUSIP_ADD_REG
```

If defined non-existing registers will be added during ```pullHreg/pullCoil/..``` ModbusIP calls.

```c
#define MODBUSIP_UNIQUE_CLIENTS
```

```c
#define MODBUSIP_MAX_READMS 100
```

task() execution limit (mS). task() trying ot process multiple input TCP packets. If execution time exceed the value task() will exit even if input packet(s) exists.

## ModbusRTU.h

```c
#define MODBUSRTU_BROADCAST 0
```

Broadcast slave id. Should be ```0``` to folow Modbus Specefication.

```c
#define MODBUSRTU_RESERVE 248
```

```c
#define MODBUSRTU_SERIAL_BUFFER 256
```

```c
#define MODBUSRTU_MAX_TIME 10
```

```c
#define MODBUSRTU_TIMEOUT 1000
```

Modbus RTU responce timeout

```c
#define MODBUSRTU_ADD_REG
```

If defined non-existing registers will be added during ```pullHreg/pullCoil/..``` ModbusIP calls.