The Teletype i2c protocol was originally created for the purpose of Teletype controlling Monome trilogy modules via i2c. It was later expanded to support other i2c devices, both as followers and as leaders (see the complete list below). This document only describes the protocol itself and does not include information on the hardware setup.  
  
The protocol is very simple. Each device gets a unique i2c address. An i2c leader sends a command to a follower device. No acknowledgment is expected from a follower device other than what is part of the i2c protocol itself. A leader can also poll followers for data by issuing a poll request and waiting for the follower to respond.  
  
each command uses the following format:  
  
**`[address byte] [command byte] [optional data bytes]`**  
  
`[address byte]` is the unique i2c device address. The protocol uses 7bit addressing, which means there are 128 possible addresses available. Depending on the i2c implementation the address can be either in LSBs or MSBs - make sure to adjust for this (typically you'd want to do a right bitshift to bring MSB addresses within the 0..127 range used in this documentation). For Monome ecosystem these addresses are typically tracked here: https://github.com/monome/libavr32/blob/master/src/ii.h (it's not mandatory to add new addresses there but it's highly recommended so that we can avoid address collisions). In some cases it's possible to connect multiple devices of the same type - typically such devices provide a way to either select their i2c address (ER-301) or select their device index (Telex) which is then added to the device's base address. Address 0 is a special address - each follower will respond to commands sent to that address. We might utilize this in the future to provide global commands.  
  
list of supported devices:
- Monome teletype (leader)
- Monome white whale (follower, leader or follower with polyearthsea firmware)
- Monome meadowphysics (same as white whale)
- Monome earthsea (same as white whale)
- Monome ansible (same as white whale)
- Telexo (follower)
- Telexi (follower)
- Mannequins just friends (follower)
- Mannequins w/ (follower)
- Orthogonal devices er-301 (follower)
- SSSR Labs sm-010 (follower)
- 16n Faderbank (follower or leader)
  
Discussion thread on lines forum: https://llllllll.co/t/teletype-i2c-protocol/13642  