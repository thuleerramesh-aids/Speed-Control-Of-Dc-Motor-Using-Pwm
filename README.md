# EX-05:Speed-Control-Of-Dc-Motor-Using-Pwm

## NAME: Thuleer R
## REG NO: 212225230285

## AIM:
To control the Speed of Dc Motor using PWM signal and Potentiometer

## COMPONENTS REQUIRED:
1. Servo motor
2. Arduino UNO
3. Potentiometer
4. NMOS Transistor
5. 9V battery
6. DC motor
7. Cables
8. Breadboard

## ALGORITHM:
1. Connect the DC motor, NMOS transistor and potentiometer to the Arduino UNO as per the circuit diagram.
2. Initialize the motor pin as output and the potentiometer pin as input.
3. Start serial communication at 9600 baud rate.
4. Read the analog value from the potentiometer using analogRead().
5. Map the analog input value to a PWM range of 0 to 255.
6. Display the mapped PWM value in the Serial Monitor.
7. Apply the PWM signal to the motor pin using analogWrite().
8. Rotate the potentiometer to vary the PWM value and control the DC motor speed.
9. Repeat the process continuously to obtain different motor speeds.

## Program
~~~C++
int MPin = 9;   //motor pin
int Analog = A0;  // Analog Input
int Ainp = 0; // Read analog input, initialized to zero  
  
void setup()
{
  
  Serial.begin(9600);
  pinMode(MPin, OUTPUT);
  pinMode(Analog, INPUT);
}

void loop()
{

Ainp = analogRead(A0);

int Speed = map(Ainp, 0, 1024, 0, 255);
delay(100);
Serial.println(Speed);
analogWrite(MPin, Speed);  

}
~~~

## Output

<img width="1171" height="718" alt="exp5ior" src="https://github.com/user-attachments/assets/5da83026-e106-4d4e-94af-fbbb254d4975" />

## Result

Thus, the Speed Control Of Dc Motor Using Pwm is created and verified.
