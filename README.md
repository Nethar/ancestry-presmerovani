# ancestry-presmerovani

Přesměrování starého webu ancestry.nethar.cz na https://atavia.nethar.cz (program Atavia 2, dříve Ancestry 2).

## download/verze

Ancestry 1.0.21.86 se při spuštění (a z nabídky) ptá na `http://ancestry.nethar.cz/download/verze`.
Když je tam vyšší číslo verze, ukáže okno „Na webových stránkách programu je ke stažení novější verze“
s textem a klikacím odkazem. Soubor je prostý text v kódování Windows-1250, řádky CRLF, 12 řádků:

| řádek | obsah |
|---|---|
| 1–4 | stabilní verze jako čtyři celá čísla |
| 5 | text verze |
| 6 | odkaz |
| 7–10 | testovací verze jako čtyři celá čísla |
| 11 | text testovací verze |
| 12 | odkaz na testovací verzi |
