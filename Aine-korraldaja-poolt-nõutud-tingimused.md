### Punktid, mille kehtivust jooksvalt igakord kontrollitakse

* [**HTML kehtivus**](https://courses.cs.ut.ee/2017/vl/spring/Main/Kehtivus) (2p/etapp)
* [**CSS kehtivus**](https://courses.cs.ut.ee/2017/vl/spring/Main/Kehtivus) (2p/etapp)
* **Kujundus, sisu ja loogika on eraldatud** (CSS, HTML, Javascript, server-side code, andmebaas) (2p/etapp)
* **Vastavus [WCAG 2.0 standardile]**(https://www.w3.org/TR/WCAG20/) ([validaator](http://achecker.ca/checker/index.php)) (NB! Kõiki nõudeid ei saa automaat kontrollida) (olenevalt tasemest kuni 2p/etapp):
 * Tase A (0,5p/etapp)
 * Tase AA (oodatav normtase) (1p/etapp)
 * Tase AAA (2p/etapp)
* **Veebilehitsejate tugi** - toetatud veebilehitsejate versioonid peaksid moodustama vähemalt 60% veebilehitsejate levikust [töölaual](http://www.netmarketshare.com/browser-market-share.aspx?qprid=2&qpcustomd=0) ja [mobiilsetes seadmetes](http://www.netmarketshare.com/browser-market-share.aspx?qprid=2&qpcustomd=1) (1p/etapp)
 * Pooled punktid saab kui toeatate vähemalt 2 enimlevinumast 10-st töölauaveebilehitsejate versioonist ja 1 enimlevinud 5st mobiillsete veebilehitsejate versioonist.
* **Aknasuuruste tugi** (1p/etapp)
 * Täispunktide saamiseks peab olema veebilehe kujundus dünaamiliselt kohanduv (testime ka http://browsershots.org/)
 * Pooled punktid saab kui on toetatud järgmised ekraanisuurused (8 enimlevinud ekraanisuurust veebi kasutamisek kasutatavatel seadmetel):
  * 1366x768
  * 1024x768
  * 1280x800
  * 768x1024
  * 1280x1024
  * 1920x1080
  * 1440x900
  * 320x480
* **Heade praktikate järgimine** (3p/etapp)
 * Veebilehitseja edasi-tagasi nuppude tugi (ka [Javascriptiga uuendatud lehtede korral](https://courses.cs.ut.ee/2017/vl/spring/Main/AJAX))
 * Infoturbe heade praktikate järgimine
  * Paroole ei tohi olla koodihoidlas
  * SQL päringud on parametriseeritud
  * XSS tõrje
 * SQL päringute head praktikad
  * Rakendus ei teosta INSERT ega UPDATE päringuid (protseduuride kasutamine andmete muutmiseks)
  * Rakendus ei teosta SELECT päringuid mittekonstantsetel tabelitel (vaadete kasutamine andmete pärimiseks)
 * [POST, GET, PUT, HEAD jt. käskude korrektne kasutamine](https://courses.cs.ut.ee/2017/vl/spring/Main/API)
 * [URI-de korrektne kasutamine](https://courses.cs.ut.ee/2017/vl/spring/Main/API)
 * Põhifunktsionaalsus (st. kõik, mis ei ole mugavusfunktsionaalsus) töötab ka Javascriptita (käitumine võib erineda javascripti toe korral käitumisest)
 * Reaktiivsete/kohanduvate veebipraktikate järgimine
  * Suhtühikute kasutamine absoluutsete asemel (st. mõõtude puhul absoluutühikuid kasutatakse vaid piltide ja muu rastergraafika juures, mujal on kasutuses suhtühikud)
  * Aknalaiusega arvestav CSS (veebilehe sisu ümber paigutamine veebilehitseja akna laiust arvestdes)
 * Koodi dokumenteerimine