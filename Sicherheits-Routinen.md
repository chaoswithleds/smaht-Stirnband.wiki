# Temperatur-Sicherheits-SupRoutine

Eine kleine Routine, welche das Bord abschaltet, sollte es zu heiß laufen.

Als "Zu heiß" definieren wir 50 Grad.

## Funktion
* `Sicherheit_Temp()`

## Input
* `CircuitPlayground.temperature()`
  * Zum Checken der Temperatur

## Output
wird die Routine ausgelöst, so gibt das System per angeschlossenem Terminal eine Nachricht (Optional)
und schaltet in den Sleep Modus