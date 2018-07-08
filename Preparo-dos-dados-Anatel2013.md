## Carga a partir do PDF
 
```sh
wget http://portal.embratel.com.br/fazum21/pdf/codigos_ddd.pdf
pdftotext -layout codigos_ddd.pdf # gera codigos_ddd.txt
grep -P "^..\s+...\s+" codigos_ddd.txt > anatel2013.txt
wc -l anatel2013.txt  # 4471
rm codigos_ddd.*
```
