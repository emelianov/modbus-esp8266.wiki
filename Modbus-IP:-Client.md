```c
void master();
```

Initialize Modbus object to operate as client.

```c
bool connect(IPAddress ip, uint16_t port = MODBUSIP_PORT);
```

Connect to remote Modbus IP server device. Return *true* on success and *false* on error. Should be run prior any server query operations unless autoConnect(true) is set.

```c
void autoConnect(bool enabled);
```

Select behavior of executing read/write/pull/push. If autoConnect disabled execution returns error if connection to slave is not already established. If autoConnect is enabled trying to establish connection during read/write/pull/push function call. *AutoConnect is disabled by default*. It's not recommendet to set AutoConnect(true) as typical connection timeout is 5 seconds and it's better to implement some smarter reconnect startegy.

```c
bool disconnect(IPAddress ip);
```

Disconnects from Modbus server.

```c
bool isTransaction(uint16_t id);
```

Returns *true* if *id* is valid active (waiting for server responce) Modbus IP transaction id.

```c
bool isConnected(IPAddress ip);
```

Returns *true* if connection to Modbus IP master is established for specified *ip*.

```c
void dropTransactions();
```

Cancels all active transactions. Each transaction callback (if attached) will called with ResultCode::EX_CANCEL event code that case.