Wait for Update.
<!--

### Host's PBDMA unit
1. fetches pushbuffer data from memory, generates commands, called "methods", from the fetched data, 
1. executes some of the generated methods itself
1. sends the remainder of the methods to engines.

- A pushbuffer contains the specifications of the operations that a GPU context is to perform for a particular client. 
- Pushbuffers are stored in memory. 
- A doubleword-sized (4-byte) unit of pushbuffer data is known as a pushbuffer entry.
- GP entries themselves are also stored in memory.
- A GP entry specifies the location and size of a pushbuffer segment (a contiguous block of PB entries) in memory.

### NV_RAMUSERD
- A user-level driver is allowed to access only a small portion of a GPU context's state. The portion of a GPU context's state that a user-level driver can access is stored in a block of memory called `NV_RAMUSERD`.
- `NV_RAMUSERD` is a user-level driver's window into `NV_RAMFC`. 
- `NV_RAMUSERD` state for each GPU context is stored in an aligned NV_RAMUSERD_CHAN_SIZE-byte block of memory. 

- To submit more methods
  - a user driver writes a PB segment to memory, writes a GP entry that points to the PB segment, 
  - updates GP_PUT in RAMUSERD, and writes the channel's handle to the NV_USERMODE_NOTIFY_CHANNEL_PENDING register 
- The RAMUSERD data structure is updated at regular intervals as controlled by the NV_PFIFO_USERD_WRITEBACK setting.

### HWW
- The GPU has multiple HW warnings/exception indicators which raise errors through interrupts to the CPU. 
- In addition to warnings the HW also uses notifications to SW for events/actions which may or may not require SW action to address.

### semaphore
- semaphore is a section of memory that is used to pass values between independent processes for the purpose of synchronization. 
  > One process waits for the semaphore to match a value. A second process writes the semaphore to a value.
- The size of a semaphore can be either 4 bytes or 16 bytes. 
  - A 4-byte semaphore contains only a 32-bit value called the PAYLOAD. 
  - A 16-byte semaphore contains the PAYLOAD and a TIMESTAMP.
  - The TIMESTAMP indicates the time when the semaphore was written


-->