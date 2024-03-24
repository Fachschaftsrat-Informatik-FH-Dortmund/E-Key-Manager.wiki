Die Root URL ist /api/v1

Es stehen 4 Bereiche zur Verfügung
- /ausleihen
- /studenten
- /ekeys
- /kasse

# /ausleihen

- Alle aktiven 
- /ausleihen

***

- Alle Verträge inkl nicht aktiv (Ende gesetzt)
- /ausleihen?alte=<irgend ein Wert, ist aber egal>


***

- /ausleihen?ekeyid=<Wert>&alte=<wert>
- /ausleihen?matrnr=<Wert>&alte=<wert>
- /ausleihen?ausleihnr=<Wert>&alte=<wert>

# /ekey

- /getEkeys
Alle Ekeys auflisten

### Mögliche Parameter:
- besitzer,zustand,berechtigung
- Filtern mit allen zusammen möglich



