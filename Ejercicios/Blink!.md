Ejemplo extraido del Ejemplo Blink.c de arduino
```C++
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```
**Ejercicio 1.**
Modificar el código para que el LED esté encendido 100 mseg y encendido 900 mseg

**Ejercicio 2.**
Modificar el código para que el LED esté encendido 50 mseg y encendido 50 mseg

**Ejercicio 3. **
Modificar el código para que el LED esté encendido 10 mseg y encendido 10 mseg