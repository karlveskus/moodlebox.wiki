# Jõudlustestid
Kasutasie esmalt http://loadimpact.com/ poolt pakutavat testi. Testisime lehte ühe kuni kahekümne kasutajaga. Sellisel koormusel ei olnud märgata üldse mingit laadimisaja muutust. 
![](http://i.imgur.com/DlIeua9.png)
Proovisime ka 100 kasutajaga, kuid ka siis ei tulnud erilist laadimisaja langust.
![](http://i.imgur.com/MzU4BwJ.png)
Teiseks kasutasime https://www.pingdom.com/ poolt pakutavat teenus, mis võimaldab näha parameetreid nagu näiteks "load time", "page size" ja muid parameetreid, mida allolev pilt näitab. Lehe kiiruse hinnanguks saime A, mis näitab, et vaatamata Angulari tõttu suhteliselt aeglasest lehe laadimiskiirusest, on tegemist siiski rahuldava tulemusega.
![](http://i.imgur.com/PBAM8vp.png)

# Optimeerimine
Lihtsuse huvides vaatleme ainult desktop vaadet:
## Enne optimeerimist
![](http://imgur.com/NCnvCpr)

## Esialgne optimeerimine:
Esimese etapina muutsime angular cli seadeid, nii et, minimiseeritaks ka javascript faile. Tulemus paranes märgatavalt:
![](http://imgur.com/68oJLPA)

## Teine optimeerimis etapp:
Järgmise sammuna lisasime lehel olevate failide compressimise. (Nginx serveri seadistustes sai tööle pandud gzip pakkimine)
![](http://imgur.com/k7p2vg4)