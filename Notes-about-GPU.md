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

### Subcontexts 
- Subcontexts  adds support to the graphics/compute engine for multiple **address spaces** and **compute state** in a single context. 
- Subcontexts are a compute feature, meaning there can be up to 64 sets of compute class state in a Context, but only one set of graphics state.
  - Each Subcontext has separate class state, a separate address space, and some separate PRI state.
  - The vast majority of Compute PRI state will be share state, meaning it will affect all Subcontexts.
### Virtual Engine
- The Graphics Engine supports 64 Virtual Engines, supporting 64 Virtual Compute Engines (VCEs) and one Virtual Graphics Engine (VGE). 
- Each Subcontext runs on one Virtual Engine. Therefore, for the Subcontexts feature, the Graphics Engine supports 64 bind points, each bind point identified by a Virtual Engine ID (VEID). 
- All virtual addresses are accompanied by a VEID, so all Compute units explicitly supply one of 64 VEIDs
- graphics-only units always use VEID0, which is explicitly supplied to the MMU, but can be implicit within graphics units. 

### Subcontext  TSG
- Subcontexts that share a context share a new type of Time Slice Group (TSG), called a Subcontext TSG
- each Channel within the Subcontext TSG belongs to exactly one Subcontext. 
- The number of Channels in a TSG is being increased to 128. 64 Subcontexts are supported, 
- each Subcontext can have two Channels, but the mapping is fully programmable.

### Host changes Channels
- When Host changes Channels, it sends FE the VEID of the new Channel.
- Address Translation Service (ATS) lets the GPU use the CPU’s page table, rather than its own page table, by providing translations from Guest Virtual Addresses to System Physical Addresses. 
  - The translations are cached in the GPU’s TLBs.
  - NV_RAMIN_SC_ENABLE_ATS(i) tells whether subcontext i is ATS enabled or not.
  - In case, set to TRUE, GMMU will look for VA->PA translations into both GMMU and ATS page tables.
  - ATS can be enabled or disabled per subcontext.

-->