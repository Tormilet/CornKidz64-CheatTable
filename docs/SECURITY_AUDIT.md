# Static security review — 2026-12-18
Scope: public version 1.0.0 (unchanged internal v0.9.2 file) identified in SHA256SUMS.txt). XML parsed and all 12 AssemblerScript blocks reviewed as text. Root contains only CheatEntries; 17 entries (root, five groups, eleven features). No global LuaScript, embedded executable, network/download calls, shell execution, file/registry operations, persistence or telemetry observed. No encoded payload observed; string.char/pack are used for JIT instruction bytes and floats. This is not a proof of absence of malware in Cheat Engine or the game.

Intentional sensitive operations: openProcess targets Corn Kidz 64.exe by name; LaunchMonoDataCollector initializes CE's Mono integration; dynamic metadata enumeration locates GameCtrl, Data and PlayerCtrl. Memory reads/writes, pause/unpause, allocateMemory/deAlloc and JIT compilation are intentional. Jump patches validate candidate patterns and original bytes, redirect two float loads or replace a conditional branch, and attempt rollback. Progress edits check save identity and old counters, then verify writes and attempt rollback. Timer writes HP, oxygen, hurtTimer and playtime every 5 ms when enabled.

## Known limitations and outstanding verification
- Process identity checks are not atomic with memory operations; do not switch CE targets while active.
- Field offsets are discovered by name without full type verification; a game update can invalidate assumptions. JIT pattern checks are not a full instruction decoder.
- Timer writes lack comprehensive scene/save lifetime checks; HP/oxygen refill is not universal invulnerability.
- EditTime lacks the transactional readback/rollback used for other counters.
- Root disable can abort on a failed jump restoration before timer cleanup. Restart game if restoration fails.
- Runtime behavior, dependency trust, network/process monitoring and antivirus scan not tested here. No claim of 100% safety.

No scripts executed during review. Original table preserved byte-for-byte; no untested fixes silently introduced.
