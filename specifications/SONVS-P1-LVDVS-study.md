# SONVS P1 — LVDVS I optional pulse audio adapter
> Phase LIX · DRAFT / NOT CANON. Candidate 1985-era extension to LVDVS I platform R1. Base R1 still faults on these previously unmapped addresses. No existing cartridge compatibility guarantee, CPU clock, actual chip, audio file or emulator. P1 is selected externally as a distinct platform profile.

## Registers
Two identical pulse channels A and B at 5010..5013 and 5014..5017 hex, formerly unmapped. All are byte read/write and nonexecutable, no mirroring. Other base addresses and behavior unchanged. Offsets 0 PER_H, 1 PER_L, 2 AMPL, 3 ACTIVA. PER_H/L form big-endian unsigned 16-bit shadow half-period, AMPL shadow unsigned 0..15 (reject high bits), ACTIVA accepts exactly 0 or 1. Read offsets 0..2 return shadows; 3 returns enabled bit. Reset shadows, enable, active amplitude/period and phase/counter all zero. Writing shadows does not change active sound. ACTIVA=1 requires nonzero shadow period, then atomically copies period and amplitude to active values, enables channel, sets phase positive and counter=period. Rewriting 1 retriggers even if enabled. ACTIVA=0 disables and clears active period/amplitude/counter/phase; shadows retained. Invalid writes fault with no effects under M8 rules. A channel with amplitude zero may be enabled but silent.

## Audio boundaries
Separate externally delivered sample ticks between CPU instructions, independent of frame boundaries. Candidate nominal sample rate 32768 samples/s for playback, but no mapping to CPU instructions or video time, no physical rate guarantee. Each tick first outputs enabled positive phase +1024*amplitude or negative phase -1024*amplitude, disabled outputs zero; sum of both channels is signed 16-bit PCM (range -30720..30720), big-endian if exported. Then each enabled counter decrements; when zero, flip phase and reload active period. No tick occurs automatically on MMIO access. Host may supply ticks after FIN. No interrupts, DMA, envelope, duty cycle changes, noise, filters or volume mixing beyond this exact sum. Rendering/audio boundary order supplied by host if both occur, not an implicit shared clock. Playback resampling and analog output separate; no claims of audible fidelity or timing compatibility.

A steady channel's nominal fundamental is 32768/(2*period) Hz (period=1 gives Nyquist, not a guaranteed useful audible tone). Example period 37 => about 442.81 Hz. Period 32 => 512 Hz. Integer period limits pitch accuracy; higher-quality SONVS profiles may add fractional periods, envelopes, sampled instruments and more channels without changing P1.

## Paper vector
M8 sequence at cartridge 8000 sets A channel period=2, amplitude=3, enable=1:
    10 00 21 50 10
    10 02 21 50 11
    10 03 21 50 12
    10 01 21 50 13
    00
B disabled. After these instructions (no intervening ticks), eight ticks output +3072,+3072,-3072,-3072,+3072,+3072,-3072,-3072. PCM octets 0C 00 0C 00 F4 00 F4 00 0C 00 0C 00 F4 00 F4 00. If B also configured period=4 amplitude=1 and both started before ticks, mixed first eight samples 4096,4096,-2048,-2048,2048,2048,-4096,-4096. Disable A before next tick => only B remains. These are arithmetic vectors, not audio playback or machine execution. For a retriggered A with period=37, amplitude=3, 74 ticks constitute one nominal cycle. A real game needs an event scheduler specifying CPU cycles, sample timing and video frame boundaries; P1 alone does not establish cycle-accurate preservation.

See [platform](LVDVS-I-platform-R1.md), [M8](Nova-Minor-M8-R1.md).
