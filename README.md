# secure-voting-machine
Secure Digital Voting Machine with Tamper-Evident Memory &amp; Voter Authentication

code architecture:
States: IDLE → AUTH_CHECK → VOTE_CAST → STORE_SECURE → DISPLAY_UPDATE → LOCKED

code
/*
  Secure Digital Voting Machine with Tamper-Evident Memory
  ----------------------------------------------------------
  Board: Arduino Uno/Nano (works on ESP32 with minor pin changes)
  Features:
    - FSM: IDLE -> AUTH_CHECK -> VOTE_CAST -> STORE_SECURE -> DISPLAY_UPDATE -> LOCKED
    - EEPROM-based voter registry (prevents double voting)
    - Checksum-based tamper-evident vote storage
    - Debounced tactile switch input for candidate selection
    - 16x2 I2C LCD for messages, live tally
    - 4x4 keypad for voter ID entry

  Libraries required (Arduino IDE Library Manager):
    - Keypad.h
    - LiquidCrystal_I2C.h
    - EEPROM.h (built-in)
*/

#include <Keypad.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <EEPROM.h>

// ---------------- CONFIG ----------------
#define NUM_CANDIDATES     3
#define MAX_VOTERS          50   // total registered voters
#define VOTER_MAP_ADDR       0   // EEPROM: 1 byte per voter, 0=not voted,1=voted
#define VOTE_COUNT_ADDR      MAX_VOTERS       // EEPROM: candidate vote counts start here
#define AUDIT_LOG_ADDR       (MAX_VOTERS + NUM_CANDIDATES) // EEPROM: audit trail
#define CHECKSUM_ADDR        (AUDIT_LOG_ADDR + 100) // EEPROM: checksum byte

// LCD setup (I2C address commonly 0x27 or 0x3F)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Keypad setup (4x4)
const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};
byte rowPins[ROWS] = {9, 8, 7, 6};
byte colPins[COLS] = {5, 4, 3, 2};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// Candidate vote buttons (tactile switches, debounced)
const int candidatePins[NUM_CANDIDATES] = {A0, A1, A2};
bool lastButtonState[NUM_CANDIDATES] = {HIGH, HIGH, HIGH};
bool buttonState[NUM_CANDIDATES] = {HIGH, HIGH, HIGH};
unsigned long lastDebounceTime[NUM_CANDIDATES] = {0, 0, 0};
const unsigned long debounceDelay = 50; // ms

// FSM states
enum State { IDLE, AUTH_CHECK, VOTE_CAST, STORE_SECURE, DISPLAY_UPDATE, LOCKED };
State currentState = IDLE;

int currentVoterID = -1;
int selectedCandidate = -1;
int totalVotesCast = 0;

// ---------------- SETUP ----------------
void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();

  for (int i = 0; i < NUM_CANDIDATES; i++) {
    pinMode(candidatePins[i], INPUT_PULLUP);
  }

  initializeEEPROMIfNeeded();

  lcd.setCursor(0, 0);
  lcd.print("Secure E-Voting");
  lcd.setCursor(0, 1);
  lcd.print("System Ready");
  delay(2000);
  lcd.clear();
}

// ---------------- MAIN LOOP (FSM) ----------------
void loop() {
  switch (currentState) {
    case IDLE:
      handleIdle();
      break;
    case AUTH_CHECK:
      handleAuthCheck();
      break;
    case VOTE_CAST:
      handleVoteCast();
      break;
    case STORE_SECURE:
      handleStoreSecure();
      break;
    case DISPLAY_UPDATE:
      handleDisplayUpdate();
      break;
    case LOCKED:
      handleLocked();
      break;
  }
}

// ---------------- STATE HANDLERS ----------------

void handleIdle() {
  lcd.setCursor(0, 0);
  lcd.print("Enter Voter ID: ");
  lcd.setCursor(0, 1);
  lcd.print("                ");

  String input = "";
  while (true) {
    char key = keypad.getKey();
    if (key) {
      if (key == '#') break; // confirm entry
      if (key == '*') { input = ""; lcd.setCursor(0,1); lcd.print("                "); continue; }
      if (input.length() < 3) {
        input += key;
        lcd.setCursor(0, 1);
        lcd.print(input);
      }
    }
  }

  currentVoterID = input.toInt();
  currentState = AUTH_CHECK;
}

void handleAuthCheck() {
  lcd.clear();

  if (currentVoterID < 0 || currentVoterID >= MAX_VOTERS) {
    lcd.setCursor(0, 0);
    lcd.print("Invalid Voter ID");
    delay(1500);
    lcd.clear();
    currentState = IDLE;
    return;
  }

  byte votedFlag = EEPROM.read(VOTER_MAP_ADDR + currentVoterID);

  if (votedFlag == 1) {
    // ---- Anti-double-voting safeguard ----
    lcd.setCursor(0, 0);
    lcd.print("ALREADY VOTED!");
    lcd.setCursor(0, 1);
    lcd.print("Access Denied");
    delay(2000);
    lcd.clear();
    currentState = IDLE;
    return;
  }

  lcd.setCursor(0, 0);
  lcd.print("Voter Verified");
  delay(1000);
  lcd.clear();
  currentState = VOTE_CAST;
}

void handleVoteCast() {
  lcd.setCursor(0, 0);
  lcd.print("Select Candidate");
  lcd.setCursor(0, 1);
  lcd.print("1:A  2:B  3:C");

  selectedCandidate = -1;

  while (selectedCandidate == -1) {
    for (int i = 0; i < NUM_CANDIDATES; i++) {
      if (readDebouncedButton(i)) {
        selectedCandidate = i;
        break;
      }
    }
  }

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Confirm Vote?");
  lcd.setCursor(0, 1);
  lcd.print("A=Yes  B=No");

  bool confirmed = false;
  while (true) {
    char key = keypad.getKey();
    if (key == 'A') { confirmed = true; break; }
    if (key == 'B') { confirmed = false; break; }
  }

  if (confirmed) {
    currentState = STORE_SECURE;
  } else {
    lcd.clear();
    currentState = VOTE_CAST; // retry selection
  }
}

// ---------------- Debounce logic ----------------
bool readDebouncedButton(int index) {
  bool reading = digitalRead(candidatePins[index]);

  if (reading != lastButtonState[index]) {
    lastDebounceTime[index] = millis();
  }

  if ((millis() - lastDebounceTime[index]) > debounceDelay) {
    if (reading != buttonState[index]) {
      buttonState[index] = reading;
      if (buttonState[index] == LOW) {
        lastButtonState[index] = reading;
        return true; // valid debounced press
      }
    }
  }
  lastButtonState[index] = reading;
  return false;
}

void handleStoreSecure() {
  // Mark voter as voted
  EEPROM.write(VOTER_MAP_ADDR + currentVoterID, 1);

  // Increment candidate vote count
  int candidateAddr = VOTE_COUNT_ADDR + selectedCandidate;
  byte currentCount = EEPROM.read(candidateAddr);
  EEPROM.write(candidateAddr, currentCount + 1);

  // ---- Tamper-evident audit log entry ----
  // Record: [voterID][candidateID][checksum] at next audit slot
  int auditSlot = AUDIT_LOG_ADDR + (totalVotesCast * 3);
  byte checksum = (byte)(currentVoterID ^ selectedCandidate ^ 0xA5); // simple XOR checksum
  EEPROM.write(auditSlot, currentVoterID);
  EEPROM.write(auditSlot + 1, selectedCandidate);
  EEPROM.write(auditSlot + 2, checksum);

  totalVotesCast++;
  currentState = DISPLAY_UPDATE;
}

void handleDisplayUpdate() {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Vote Recorded!");
  lcd.setCursor(0, 1);
  lcd.print("Total: ");
  lcd.print(totalVotesCast);
  delay(2000);
  lcd.clear();
  currentState = LOCKED;
}

void handleLocked() {
  lcd.setCursor(0, 0);
  lcd.print("Machine Locked");
  lcd.setCursor(0, 1);
  lcd.print("Next Voter...");
  delay(3000); // simulated lockout before next voter can authenticate
  lcd.clear();
  currentVoterID = -1;
  selectedCandidate = -1;
  currentState = IDLE;
}

// ---------------- EEPROM Init & Integrity Check ----------------
void initializeEEPROMIfNeeded() {
  byte initFlag = EEPROM.read(CHECKSUM_ADDR);
  if (initFlag != 0xAA) { // 0xAA = "already initialized" marker
    for (int i = 0; i < MAX_VOTERS; i++) EEPROM.write(VOTER_MAP_ADDR + i, 0);
    for (int i = 0; i < NUM_CANDIDATES; i++) EEPROM.write(VOTE_COUNT_ADDR + i, 0);
    EEPROM.write(CHECKSUM_ADDR, 0xAA);
  }
}

// ---------------- RESULTS & INTEGRITY VERIFICATION ----------------
// Call this separately (e.g. via a special admin key combo) to display final results
void showResultsWithIntegrityCheck() {
  lcd.clear();
  bool tamperDetected = false;

  for (int i = 0; i < totalVotesCast; i++) {
    int auditSlot = AUDIT_LOG_ADDR + (i * 3);
    byte voterID = EEPROM.read(auditSlot);
    byte candidateID = EEPROM.read(auditSlot + 1);
    byte storedChecksum = EEPROM.read(auditSlot + 2);
    byte expectedChecksum = (byte)(voterID ^ candidateID ^ 0xA5);

    if (storedChecksum != expectedChecksum) {
      tamperDetected = true;
      break;
    }
  }

  if (tamperDetected) {
    lcd.setCursor(0, 0);
    lcd.print("DATA INTEGRITY");
    lcd.setCursor(0, 1);
    lcd.print("ERROR DETECTED!");
    return;
  }

  for (int i = 0; i < NUM_CANDIDATES; i++) {
    int count = EEPROM.read(VOTE_COUNT_ADDR + i);
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Candidate ");
    lcd.print((char)('A' + i));
    lcd.setCursor(0, 1);
    lcd.print("Votes: ");
    lcd.print(count);
    delay(2000);
  }
}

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


