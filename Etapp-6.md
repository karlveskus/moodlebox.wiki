# Optimeerimine
Lihtsuse huvides vaatleme ainult desktop vaadet:
## Enne optimeerimist
![](http://i.imgur.com/NCnvCpr.png)

## Esialgne optimeerimine:
Esimese etapina muutsime angular cli seadeid, nii et, minimiseeritaks ka javascript faile. Tulemus paranes märgatavalt:
![](http://i.imgur.com/68oJLPA.png)

## Teine optimeerimis etapp:
Järgmise sammuna lisasime lehel olevate failide compressimise. (Nginx serveri seadistustes sai tööle pandud gzip pakkimine)
![](http://i.imgur.com/HAdsWuH.png)

# Jõudlustestid
![](http://i.imgur.com/OKYuhiJ.png)
Kasutasime esmalt http://loadimpact.com/ poolt pakutavat testi. Testisime lehte ühe kuni kahekümne kasutajaga. Sellisel koormusel ei olnud märgata üldse mingit laadimisaja muutust. 
![](http://i.imgur.com/DlIeua9.png)
Proovisime ka 100 kasutajaga, kuid ka siis ei tulnud erilist laadimisaja langust.
![](http://i.imgur.com/MzU4BwJ.png)
Teiseks kasutasime https://www.pingdom.com/ poolt pakutavat teenus, mis võimaldab näha parameetreid nagu näiteks "load time", "page size" ja muid parameetreid, mida allolev pilt näitab. Lehe kiiruse hinnanguks saime A, mis näitab, et vaatamata Angulari tõttu suhteliselt aeglasest lehe laadimiskiirusest, on tegemist siiski rahuldava tulemusega.
![](http://i.imgur.com/PBAM8vp.png)

# Automaattestid
Testisime API kasutamise kahte võimalust - tagasiside andmist ning selle eemaldamist.
Testid asuvad /tests/apiTest.js ning käsk nende käivitamiseks on "node apiTests.js". Testide vastused väljastatakse konsooli.