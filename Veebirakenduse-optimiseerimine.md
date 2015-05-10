# Veebirakenduse optimiseerimine

## Enne optimiseerimist.

Enne optimiseerimist kasutatud analüsaatorite tulemused olid: 
### PageSpeed Insights
![](http://i259.photobucket.com/albums/hh300/ingi9/PageSpeed%20Insights_enne_zps3rextj7t.png)

## Peale optimiseerimist.
### PageSpeed Insights
![](http://i259.photobucket.com/albums/hh300/ingi9/PageSpeed%20Insights_paumlrast_zps70uwo68k.png)

## Optimiseerimise protsessi kirjeldus

### Enable Compression

Ei teinud, kuna gzip compression ei toimi "echo" puhul ning kõik projektis kasutavad formid on tehtud kasutades echot.

### Eliminate render-blocking JavaScript and CSS in above-the-fold content 

Tegime JavaScripti laadimise asünkroonseks (leht ei oota enam enne laadimist javaScripti kohale jõudmist). 

CSS inline ei teinud, kuna meil ei soovitata seda teha.

### Minify JS, CSS, Images, HTML

Minimiseerisime JavaScripti, CSS-i, pildid(validaatorite ikoonid).

Ei minimiseerinud HTML-i, kuna arendusprotsess ei ole veel läbi ning võib olla vaja teha HTML-is veel muudatusi.


### Leverage browser caching

Määratud piirangud, kaua staatilisi objekte salvestatakse. (ei laeta kõike kogu aeg uuesti)