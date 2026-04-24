#include <Servo.h>

// Pin definitions
#define RED_LED 2
#define GREEN_LED 3
#define SERVO_PIN 4

// Stepper motor pins (example)
#define STEP_X 5
#define DIR_X 6
#define STEP_Y 7
#define DIR_Y 8

Servo myServo;

// Function prototypes
bool detectFormat();
void moveStepper(int stepPin, int dirPin);

void setup() {
  Serial.begin(9600);

  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);

  pinMode(STEP_X, OUTPUT);
  pinMode(DIR_X, OUTPUT);
  pinMode(STEP_Y, OUTPUT);
  pinMode(DIR_Y, OUTPUT);

  myServo.attach(SERVO_PIN);

  Serial.println("System Start");
}

void loop() {
  // Step 1: Clipping of paper
  Serial.println("Clipping paper...");
  delay(1000);

  // Step 2: Image insertion
  Serial.println("Insert image...");
  delay(1000);

  // Step 3: Detect format
  if (!detectFormat()) {
    Serial.println("Format NOT proper");
    digitalWrite(RED_LED, HIGH);
    delay(2000);
    digitalWrite(RED_LED, LOW);
    return; // Restart loop
  }

  // Proper format
  Serial.println("Format proper");
  digitalWrite(GREEN_LED, HIGH);
  delay(1000);

  // Step 4: Convert to machine level
  Serial.println("Converting to machine level...");
  delay(1000);

  // Step 5: Servo ON
  Serial.println("Servo ON");
  myServo.write(90); // Move servo
  delay(1000);

  // Step 6: Stepper motors
  Serial.println("Stepper X ON");
  moveStepper(STEP_X, DIR_X);

  Serial.println("Stepper Y ON");
  moveStepper(STEP_Y, DIR_Y);

  // Step 7: Servo OFF
  Serial.println("Servo OFF");
  myServo.write(0);
  delay(1000);

  // Step 8: Process completion
  bool processComplete = true; // Change logic if needed

  if (processComplete) {
    Serial.println("Process Completed");
    digitalWrite(GREEN_LED, LOW);
    Serial.println("LED screen OFF");
    while (1); // Stop system
  } else {
    Serial.println("Process NOT complete, restarting...");
  }
}

// Function to simulate format detection
bool detectFormat() {
  // Simulate condition (change with sensor/input logic)
  int value = random(0, 2);
  return value == 1;
}

// Function to run stepper motor
void moveStepper(int stepPin, int dirPin) {
  digitalWrite(dirPin, HIGH);

  for (int i = 0; i < 200; i++) {
    digitalWrite(stepPin, HIGH);
    delayMicroseconds(800);
    digitalWrite(stepPin, LOW);
    delayMicroseconds(800);
  }
}