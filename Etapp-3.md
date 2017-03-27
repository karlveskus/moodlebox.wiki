## 1. Andmebaasi andmete esitamine:
Admin õigustega sisselogides näeb admin paneelis hetkel registreerunud kasutajate listi: <br>
**Admin kontosse sisselogimise andmed:** <br>
email: admin@admin.com <br>
parool: 12345

## 2. Javascriptiga lehe muutmine:
Tegelikult on see algusest peale juba olemas olnud. Tervet front-endi jooksutab sisuliselt javascript. Ehk võiks esitamise kuupäevaks näiteks eelmise etapi märkida? :)

## 3. Interaktiivne abiinfo:
Registreerimiskasti valesti info sisestamisel tulevad input väljade kõrvale hüüumärgid. Neile hiirega peale minnes, näeb abistavaid tekste.

## 4. Audentinutele sisu
## 5. Leheosade hilisem laadimine
Kasutame näiteks andmebaasist pärimisel asünkroonseid võtteid (Node's saab edukalt rakendada sellist lähenemist kasutades nn. callbacke). See tähendab seda, et ülejäänud leht ei oota baasi päringute taga. Seda on edukalt demostreeritud näiteks admin paneelis, kus on selgelt näha, et baasist tulnud info tuleb lehele hiljem kui muu info. Sama asja tehakse ka kõige muuga, mille laadimine pole hädavajalik ülejäänud lehe sisu näitamiseks.