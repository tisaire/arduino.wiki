Hello World Básico
```C++
void setup()                    // run once, when the sketch starts
{
  Serial.begin(9600);           // set up Serial library at 9600 bps
  
  Serial.println("Hello world!");  // prints hello with ending line break 
}

void loop()                       // run over and over again
{
                                  // do nothing!
}
```
**Ejercicio 1.**
Hacer que escriba Hello world cada segundo

**Ejercicio 2.**
Hacer que repita lo que has escrito en el terminal

**Ejercicio 3.**
Hacer que Escriba mensajes diferentes en función de los que escribas en el terminal

**Ejercicio 4.**
Hacer que Escriba mensajes en encriptacion cesar