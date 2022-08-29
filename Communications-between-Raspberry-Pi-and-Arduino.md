The communications between Arduino and Raspberry are based on serial communication. Two libraries, one for the raspberry and one for Arduino, have been implemented to perform this communications. This page is about to explain about the installation of the libraries, their usage and later how they work. This library is able to send from 0 to 16 byte arrays. Is full duplex and non-blocking. 

# Installation of the libraries
All the code can be found in the [comm](https://github.com/fssecur3/smart-home/tree/main/comms) folder in the root if this repository. 

## Installation into Raspberry Pi

1. Clone this repository into the raspberry pi
2. Create a symbolic link into your python working directory with command `ln -s <Repository_directory>/Python_Uart_Lib.py <Working_Dir>/Python_Uart_Lib.py>`
3. Import the libraries in your python main file:
```python
from Python_UART_Lib import UARTLib
from Python_UART_Lib import UART_Code
```
4. Add user to `dialout` group: `sudo usermod -aG dialout <user>`

## Installing the Arduino's library

Copy code into the personal lib folder, usually `$HOME/Arduino/libraries` or `/usr/share/arduino`.

```bash
ln -s $PWD <Personal_Lib_Folder>
```
In Arduino IDE go to `Sketch->Import Library->Arduino_UART_Lib`

In Arduino's main file (something.ino) add the source import:
```C
#import "ArduinoUARTLib.h"
```
# Usage of the libraries
The libraries use UART for communication so is important NOT TO use serial communication using the same medium for other proposes. The intended way to use this code is working with the serial port given by the USB connection so avoiding to use a voltage shifter.

The communication between Raspberry Pi and Arduino is performed in a server-client paradigm. The Python code in Raspberry acts as client and Arduino as a server. So, The Raspberry requests services to the Arduino, sending data if necessary. Arduino runs the commands and returns the status. Data is also returned if necessary.

The possible commands are defined in [Python_UART_Lib.py](https://github.com/fssecur3/smart-home/blob/main/comms/Python_UART_Lib.py) for Raspberry Pi and on [ArduinoUARTLib.h](https://github.com/fssecur3/smart-home/blob/main/comms/Arduino_UART_Lib/ArduinoUARTLib.h) and shown on table below:

| **Code**       | **Data sent**                                      | **Data Received**                               | **Description**                                                   |
|----------------|----------------------------------------------------|-------------------------------------------------|-------------------------------------------------------------------|
| LUM            | New desired threshold, int format, 4 bytes or None | Actual luminosity. Int format, 4 bytes.         | Changes the luminosity threshold. Returns current luminosity.     |
| TMP            | None                                               | Actual Temperature. Float format, 4 bytes.      | Gets the temperature measured by the sensor.                      |
| SET_LIGHTS_ON  | 0 if all or [1-5]. Char format, 1 byte.            | None                                            | Sets lights on. Sending zero will set all lights.                 |
| SET_LIGHTS_OFF | 0 if all or [1-5]. Char format, 1 byte.            | None                                            | Sets lights off. Sending zero will set all lights.                |
| GET_LIGHTS     | 0 if all or [1-5]. Char format, 1 byte.            | Char array of size 5 if asked for all or size 1 | Returns if the asked light is set. Sending 0 asks for all lights. |
| SET_AUTOMODE   | 0 or 1. Char format, 1 byte.                       | None                                            | Sets or unsets the automode of the lights.                        |
| GET_AUTOMODE   | None                                               | 0 or 1. Char format, 1 byte.                    | Gets if the automode is set.                                      |
| OCCUPIED       | None                                               | 0 or 1. Char format, 1 byte.                    | Gets if there's someone or not in the house.                      |
| ERROR          | None                                               | None                                            | No connection could be established.                               |

## Usage of the python library on Raspberry Pi.
The aim of the Raspberry Pi Python_UART_Lib is to send commands and get the response from the arduino.

Refer to (https://github.com/fssecur3/smart-home/blob/main/comms/Python_UART_Lib_Simple_Test.py) and (https://github.com/fssecur3/smart-home/blob/main/comms/Python_UART_Lib_Simple_Test.py) as examples of library usage.

The library object is instantiated using its constructor `uart = UARTLib(<serial_port>,<serial_speed>)`.

The library is used from python with sentence `(code_out, data_out, length_out) = uart.send(code, data)`. This sentence will send the desired command to the Arduino and will get the response from it returned as return parameters. Its input parameters are:
 - **code:** One of the defined codes in UART_Code class. See table above.
 - **data:** A _bytes_ type data with maximum length of 16 bytes.

And return variables are:
 - **code_out:** ACK if command worked, NACK else.
 - **data_out:** Data received from arduino in _bytes_ format type.
 - **length_out:** Size of the data array received.

## Usage of the Arduino library
The aim of ArduinoUARTLib is to receive commands from the Raspberry, parse them, execute them, and send back the result.

Refer to (https://github.com/fssecur3/smart-home/tree/main/comms/Arduino_Lib_UART_Full_Test) and (https://github.com/fssecur3/smart-home/tree/main/comms/Arduino_Lib_UART_Test) as examples of library usage.

To use the Arduino library is needed to instantiate and configure the Arduino_UART_Lib object on setup:

```C
#include <ArduinoUARTLib.h>
...
Arduino_UART_Lib uart;
...

setup(){
...
  uart = Arduino_UART_Lib();
  uart.setup(9600);
..
}

```

To be non-blocking, the _ArduinoUARTLib_ is implemented with a state machine that must be run every iteration of the main loop.This machine needs parameters:
 - **`message_code_t * rcv_code`:** The received code will be stored in this memory position after correctly receiving a message.
 - **`char * data`:** The received data will be stored in this buffer given by the user.
 - **`int * len`:** After correctly receiving a message will contain the length of the data received.

When a complete message is received, the state machine returns true showing that the output parameters have a correct value. The intended way to receive messages is to use the state machine and a _switch case_ clause as shown:

```C
int len;
char data[16];
message_code_t rcv_code;

loop{
if(uart.run_rcv(&rcv_code, data, &len)) {
    switch (rcv_code) {
     case LUM: {
        ...
        	
        break;
      }
      case TMP: {
        ...
        break;
      }
      case SET_LIGHTS_OFF: { 
        ...
        break;
      }
      ....
}
```
To send messages responding to the commands there is the function `bool Arduino_UART_Lib::send(bool success, void * data, int len)` accepting the following parameters:
 - **sucess:** Boolean variable indicating if the command was executed properly.
 - **data:** A pointer pointing to the data buffer wanted to send as a response of the command.
 - **len:** The length of the data buffer.

As an example here there is shown the implementation of command GET_LIGHTS receiving a division number and returning if the light is set or not:
```C
case GET_LIGHTS: {
        recvd = (long int) data[0];
        i = 0;
        if (recvd == 0) {
          char vals[5];
          for (int v = 0; v < num_divs; v++) {
            vals[v] = digitalRead(pins[v]) == HIGH ? 0x1 : 0x0;
          }
          uart.send(true, vals, sizeof(vals));
        } else {
          while (i < num_divs && divs[i] != NULL && divs[i] != recvd) { i++; }
          if (i == num_divs) {
            uart.send(false, NULL, 0);
          } else {
            char val = digitalRead(pins[i]) == HIGH ? 0x1 : 0x0;
            uart.send(true, &val, sizeof(val));
          }
        }
        
        break;
      }
```

# Library insides
This section is about explaining how the library works. UART is physical layer. UART can only send and receive 8 bits messages so a superior layer is defined to send and join packages. The datagrams have are created using a 4 bits code (have been defined in the table above), a data length and a payload up to 16 bytes long:
![](https://github.com/fssecur3/smart-home/blob/main/wiki_images/datagram.png)

## Python library

The python library gets as parameters the code and the data to send. This is hold by the `send` function that tries 4 times to establish connection with the arduino, otherwise returns ERROR:

```python
    def send(self, code, data):

        count = 0
        out_code = UART_Code.ERROR
        out_data = None
        out_length = -1

        if data != None and type(data) != bytes:
            raise Exception("code parameter must be type bytes on None")

        (out_code, out_data, out_length) = self.__inside_send(code, data)
        while out_code == UART_Code.ERROR and count < MAX_COUNT:
            (out_code, out_data, out_length) = self.__inside_send(code, data)
            count = count + 1
        self.s.reset_input_buffer();
        return out_code, out_data, out_length
```

This function uses `__inside_send()` to perform the actual communication. 

`__inside_send()` gets the parameters and sets a time out. Then tries to send via UART the command created:

```python
        header = chr(in_code | data_len << 4)
        try:
            if in_data is not None:
                to_write = header.encode() + in_data
            else:
                to_write = header.encode()
            self.serial.write(to_write)
```
Then waits for a response and parses it byte per byte:
```python
            byte = self.s.read(1)
            code = int.from_bytes(byte, 'little') & 0x0F  # Lower bits
            length = (int.from_bytes(byte, 'little') & 0xF0) >> 4  # Upper bits
            while byte_count < length:
                data.append(int.from_bytes(self.s.read(1),'little'))
                byte_count = byte_count + 1
```
 And returns the received values.

## Arduino library

To hold non-blocking communications, ArduinoUARTLib works with a state machine defined as follows:
![](https://github.com/fssecur3/smart-home/blob/main/wiki_images/datagram.png)

And the messages are managed with the following structures:

```C
typedef struct {
	message_code_t code 	: 4;
	int len					: 4; //Max 16 bytes datalen
} message_defined_header_t;

typedef union{
	message_defined_header_t df_header;
	char char_header;
} message_header_t;

typedef struct {
	message_header_t header;
	//char index;					//Number of datagram.
	char data[MAX_DATA_LEN];
} message_t;

typedef struct {
	char 					data_it;   	//Bytes received
	char 					data_top;	//Bytes to receive
	unsigned long			time;		//For timeout
} rcv_counters_t;
```