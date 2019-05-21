# Adafruit Flora Bluefruit LE
`https://learn.adafruit.com/adafruit-flora-bluefruit-le/overview`

- [Adafruit Flora Bluefruit LE](#adafruit-flora-bluefruit-le)
  - [PINS](#pins)
  - [MODI](#modi)
  - [Beispiele mit Beispiel Code](#beispiele-mit-beispiel-code)


## PINS
- Input
  - 3,3v
- GND
  - Ground
- TX
  - DATA - Output
- RX
  - DATA - Input
- Mode
  - Schaltet zwischen den Command und Data mode
  - braucht auch 3,3v
    - Die beiden Modi sind:
      - Command Mode (High )
      - UART/DATA (Low)
    - Kann man auslassen, wird dann vom Switch auf dem Bord belegt. Der pin überlagert den Switch
    - Dann muss der CTS mit GND verbunden sein!!!

————————————————————————————————
## MODI

### Data Mode
- Daten Transfer
- empfangen am RX pin
- gesendet am TX pin

### CMD Mode
- AT-style Kommandos Möglich


—————————————————————————————————
## Beispiele mit Beispiel Code

### BLEUart
- Erlaubt es text zwischen handy und Circuit zu senden
- Mode = CMD mode
- https://learn.adafruit.com/adafruit-flora-bluefruit-le/bleuart

### ATCommand
- erlaubt es AT commands auszuführen
- Mode = CMD mode 
- https://learn.adafruit.com/adafruit-flora-bluefruit-le/atcommand

### UriBeacon
- hierdurch wird der Bacon zum Beacon
- Mode = CMD Mode
- https://learn.adafruit.com/adafruit-flora-bluefruit-le/uribeacon

——————————————————————————————————