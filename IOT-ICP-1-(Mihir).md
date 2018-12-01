Objective:
To control traffic lights by a switch using Arduino Board.

Components:

1) Arduino Board
2) Three LEDs
3) Three 220 ohm resistor
4) One 10k ohm resistor
5) Breadboard
6) Connectors

Description:
In the experiment, we created a circuit with Arduino board and Breadboard which imitates a traffic signal, switching three lights in a row on and off.

Source Code:

     int switchState = 0;
     void setup() {
        pinMode(3, OUTPUT);
        pinMode(4, OUTPUT);
        pinMode(5, OUTPUT);
        pinMode(2, INPUT);
       }

     void loop(){
       switchState = digitalRead(2);

      if(switchState == HIGH){
      for(int i =0; i<5; i++){
      digitalWrite(3, LOW);
      digitalWrite(4, LOW);
      digitalWrite(5, HIGH);

      delay(200); // wait for a quarter seconds
  
      digitalWrite(3, LOW);
      digitalWrite(4, HIGH);
      digitalWrite(5, LOW);
      delay(200);

      digitalWrite(3, HIGH);
      digitalWrite(4, LOW);
      digitalWrite(5, LOW);
      delay(200);
      }
      }
      digitalWrite(3, LOW);

    }
  

Video Link - https://www.youtube.com/watch?v=EFE3PnlxbP4
  