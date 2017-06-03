How to use.

Compile the mcp9808.cpp file. 

In i2c-dev.h change the path `define I2C_SMBUS_PATH` for the Linux i2c file - default is set with `/dev/i2c-1`.
Set in `#define MCP9808_I2CADDR_DEFAULT` the IC2 Bus Adress of the device (standard is `0x18`).

Now this should work. Maybe somewhen I have time to make these settings soft coded.