# secure-voting-machine
Secure Digital Voting Machine with Tamper-Evident Memory &amp; Voter Authentication

code architecture:
States: IDLE → AUTH_CHECK → VOTE_CAST → STORE_SECURE → DISPLAY_UPDATE → LOCKED

IDLE – waiting for voter authentication (keypad PIN or RFID card swipe)
AUTH_CHECK – verifies voter ID against a "voted list" stored in EEPROM (prevents double voting — the surprising part)
VOTE_CAST – debounced tactile switch input for candidate selection
STORE_SECURE – writes vote to EEPROM with a checksum/hash byte (tamper-evidence)
DISPLAY_UPDATE – shows "Vote Recorded" on LCD, updates internal tally
LOCKED – machine locks after each vote until next authentication (prevents ballot stuffing)

Each vote record = [candidate_id][timestamp][checksum]

Hardware 
MCU: Arduino Uno/Nano or ESP32 (ESP32 preferred — matches your existing project experience)
Storage: External EEPROM (24LC256) via I2C, or internal flash if ESP32
Display: 16x2 LCD (I2C) for messages + 7-segment for live vote count
Input: 4x4 keypad (voter ID/PIN) + tactile switches (candidate selection) with software debouncing
Optional: RFID module (RC522) instead of keypad — makes it visually striking in a demo

Hardware wiring 
Keypad rows/cols → pins 9,8,7,6 / 5,4,3,2
Candidate buttons → A0, A1, A2 (with INPUT_PULLUP, so wire button to GND)
LCD → I2C (SDA/SCL)

FSM-based control logic (IDLE → AUTH → VOTE → SECURE STORE → RESULTS)
 EEPROM voter registry — blocks double voting
 Checksum-verified vote records — flags tampering instead of showing corrupted results
 Debounced tactile switch input for reliable candidate selection
Full audit trail, cross-verifiable against authenticated voter count
Built during my Embedded Systems Internship at @Codec Technologies.


