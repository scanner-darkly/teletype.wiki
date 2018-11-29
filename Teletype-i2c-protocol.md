### Teletype i2c protocol

The Teletype i2c protocol was originally created for the purpose of Teletype controlling Monome trilogy modules via i2c. It was later expanded to support other i2c devices, both as followers and as leaders (see the complete list below). This document only describes the protocol itself and does not include information on the hardware setup.  
  
The protocol is very simple. Each device gets a unique i2c address. An i2c leader sends a command to a follower device. No acknowledgment is expected from a follower device other than what is part of the i2c protocol itself. A leader can also poll followers for data by issuing a poll request and waiting for the follower to respond.  
  
### Format
Each command uses the following format:  
  
**`[address byte] [command byte] [data bytes (optional)]`**  
  
`[address byte]`  
> The unique i2c device address as unsigned byte. The protocol uses 7bit addressing, which means there are 128 possible addresses available. Depending on the i2c implementation the address can be either in LSBs or MSBs - make sure to adjust for this (by right bitshifting MSB address by 1). For Monome ecosystem these addresses are typically tracked here: https://github.com/monome/libavr32/blob/master/src/ii.h (it's not mandatory to add new addresses there but it's highly recommended so that we can avoid address collisions). In some cases it's possible to connect multiple devices of the same type - typically such devices provide a way to either select their i2c address (ER-301) or select their device index (Telex) which is then added to the device's base address. Address 0 is a special address - each follower will respond to commands sent to that address. We might utilize this in the future to provide global commands.  
  
`[command byte]`  
> The command as unsigned byte. Each device has its own set of commands, so each device can have up to 256 commands in total. However, range 0xC0-0xFF is reserved for future use.  
  
`[data bytes (optional)]`  
> Additional parameters as unsigned byte array. Optional for those commands that don't require parameters. This is sent as a byte array, so parameters of any other data types should be converted by the leader and reassembled by the follower. Or if you need to pass a signed byte you can simply cast it before sending / after receiving.  
  
The following lists some commonly used commands - it wouldn't be practical to list every single one as there are hundreds of them. For others please refer to [Teletype source code](https://github.com/monome/teletype/tree/master/src/ops).
  
### ER-301  
Device address: `0x31 / 0x32 / 0x33`  
    
| command | format | parameters |
| --- | --- | --- |
| set CV | `0x11 I H L` | `I` - output (0..99), `H`/`L` - value as signed int, high/low byte (16384 will produce 10V) |
| set CV slew | `0x12 I H L` | `I` - output (0..99), `H`/`L` - slew value in ms as signed int, high/low byte |
| set gate | `0x00 I S` | `I` - output (0..99), `S` - state (0 - low, 1 - high) |
    
### List of supported devices:
- Monome Teletype (leader)
- Monome White Whale (follower, leader or follower with polyearthsea firmware)
- Monome Meadowphysics (same as white whale)
- Monome Earthsea (same as white whale)
- Monome Ansible (same as white whale)
- Telexo (follower)
- Telexi (follower)
- Mannequins Just Friends (follower)
- Mannequins W/ (follower)
- Orthogonal Devices ER-301 (follower)
- SSSR Labs SM-010 (follower)
- 16n Faderbank (follower or leader)
  
Discussion thread on lines forum: https://llllllll.co/t/teletype-i2c-protocol/13642  