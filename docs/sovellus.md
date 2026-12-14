# Selainsovellus

[English](app.md) | **Suomi**

`app/uponor-clean-app.html` näyttää puhdistamon tilan ja sähkönkulutuksen suoraan Shellystä. Home Assistantia ei tarvita. Sovellus on yksi HTML-tiedosto, joka ei hae mitään internetistä. Shelly voi jakaa sen itse, jolloin se aukeaa kotiverkossa myös puhelimella.

[Kokeile sovellusta demossa](https://fraatti.github.io/uponor-clean-shelly/demo/?lang=fi) ilman Shellyä (ks. [Demo](#demo)).

Sovelluksessa on kaksi näkymää, joiden välillä vaihdetaan otsikon vieressä: **Kuva** ja **Tiedot**.

![Selainsovellus: Kuva](img/sovellus_kuva.jpg)

## Kuva

Kuva-näkymä on sama piirros kuin Home Assistant -kortissa ([kortin ohje](../ha-card/README.md)). Home Assistantia se ei tarvitse: kortin koodi on sovelluksen sisällä, ja tiedot tulevat suoraan Shellystä.

- puhdistamo sivuleikkauksena tai ylhäältä, letkut, pumppujen virtaus, säiliöiden pinnat ja lietekerros vaiheen mukaan
- vaihe ja sen eteneminen, seuraava ulospumppaus, panokset, teho, energia vuorokaudessa, pinnan arvio, kemikaali ja lietemuistutus
- aikajana tehoineen 2, 6 tai 48 tunnin ajalta; aikajanaa voi selata ja toistaa, jolloin piirros näyttää valitun hetken
- lokikirja

Tietokoneen näytöllä koko näkymä mahtuu ikkunaan ilman vierittämistä: piirros ja sen alla aikajana ovat vasemmalla, vaihe, tiedot ja lokikirja oikealla. Piirroksen koko seuraa ikkunan korkeutta. Puhelimessa osat ovat allekkain.

Kemikaalin määrän ja lietelaskurin voi syöttää kynäkuvakkeesta. Sovellus tallentaa ne suoraan Shellyn skriptille. Täysi kemikaaliastia on 20 l, ja sitä suurempi luku tallennetaan 20 litrana.

Teho ja energia tulevat Shellyn tallentamasta minuuttihistoriasta (noin 7 vuorokautta). Vaiheita ja panoksia Shelly ei tallenna, joten sovellus päättelee menneet vaiheet minuuttitehoista (ks. [Menneet vaiheet](#menneet-vaiheet)). Siksi aikajana, panokset päivittäin ja pinnan arvio näyttävät viimeisen viikon heti, millä laitteella tahansa. Kun sovellus on auki, se käyttää skriptin omaa vaihetta, ja selain muistaa sen 8 vuorokautta. Varoitukset, seuraavan ulospumppauksen aika ja lokikirja tunnetaan vain ajalta, jolloin sovellus on ollut auki; muulta ajalta varoitusta ei näytetä.

### Menneet vaiheet

Puhdistamon ohjausyksikkö ajaa vaiheet aina samassa järjestyksessä ja samoilla kestoilla, ja jokaisella vaiheella on oma tehotasonsa (ilmastus noin 57 W, kompressori noin 43 W, kemikaalipumppu noin 16 W, lepo noin 4 W). Sovellus luokittelee jokaisen minuutin tehotason minuutin pienimmästä ja suurimmasta tehosta ja lukee tasojen sarjan ohjausyksikön vaihejärjestyksenä. Puhdistusjakso sovitetaan ulospumppauksesta taaksepäin, koska sen kestot ovat tarkat.

Tarkkuus testilaitteella: Home Assistantin tallentamia skriptin vaiheita vastaan 84 tunnin ajalta vaihe oli oikein 98,3 % ajasta ja jakso (odotus, puhdistus, loma) 99,9 % ajasta, ja kaikki 6 ulospumppausta löytyivät. Simulaattorissa vaihe oli oikein 99,2–99,5 % ajasta. Lyhyet vaiheet ovat epätarkimpia: annostelu (10 s) ja lietteenpalautus (1–2 min) mahtuvat yhteen minuuttiin. Jos tehohistoria päättyy kesken puhdistusjakson (ei vielä ulospumppausta), jakso sovitetaan eteenpäin ilmastuksen lopusta, jolloin kemikaalin täyttö alkaa.

Panoslaskuri, lietelaskuri ja kemikaalin määrä lasketaan taaksepäin selaimen näkemistä lukemista: jokainen panos (ulospumppaus, joka kesti vähintään 700 s, kuten skriptissä) on kasvattanut panos- ja lietelaskuria yhdellä, ja jokainen annos on vähentänyt kemikaalia 0,04 l (tai skriptin asetuksen `dose_l` verran). Laskurit eivät mene alle nollan. Lietelaskurin nollauksen ajan sovellus saa skriptiltä, joten sen ajalta, jolloin sovellus ei ollut auki, nollaus näkyy oikeassa kohdassa. Kemikaalin lisäystä tai panoslaskurin muutosta tältä ajalta ei voi nähdä tehosta.

## Tiedot

![Selainsovellus: Tiedot](img/sovellus.jpg)

- **Nyt**: vaihe, jakso ja vaihekoodi (esim. `S103`), vaiheen alkamisaika ja eteneminen firmwaren vaiheajoista.
- **Seuraava ulospumppaus** kellonaikana ja aikana siihen. Odotusjaksossa sovellus näyttää, milloin loma-automatiikka alkaa, jos aloitustasoa ei saavuteta. Lisäksi näkyy viimeisin ulospumppaus.
- **Teho** normalisoituna 230 V:iin (alla mitattu teho ja jännite) noin 3 sekunnin välein, **panokset**, **kemikaali** ja sen riittävyys sekä **lietelaskuri**.
- **Varoitukset** palkkina sivun yläosassa.
- **Tehonkulutus** käyränä 6 tunnin, 24 tunnin tai 3 vuorokauden ajalta. Käyrä on normalisoitu 230 V:n jännitteelle samalla kaavalla kuin skriptissä, joten jännitteen vaihtelu ei heiluta tasoja (ilmastus noin 57 W, sisäänpumppaus noin 43 W). 6 ja 24 tunnin näkymässä käyrällä on piste minuutin välein, 3 vuorokauden näkymässä 5 minuutin keskiarvo. Käyrän yläpuolella on valitun jakson keskiteho ja energia mitattuina. Osoittimen kohdalla näkyy normalisoitu teho sekä mitattu teho ja jännite.
- **Tapahtumat** sinä aikana, kun sovellus on auki: vaihemuutokset, valmiit panokset, varoitukset, kemikaalin ja laskurien syötöt sekä skriptin käynnistykset.
- **Laite**: skriptin ja Shellyn versio, käyntiaika ja kellon tila.

Sovellus on suomeksi tai englanniksi (selaimen kielen mukaan tai asetuksista). Vaalea ja tumma teema seuraavat käyttöjärjestelmää. Kapealla näytöllä tiedot ovat allekkain, ja piirros mahtuu leveyteen (suurennuspainike näyttää sen suurempana).

<img src="img/sovellus_kapea.jpg" alt="Sovellus kapealla näytöllä" width="300">

## Avaaminen

Sovellus ottaa yhteyden Shellyyn kotiverkossa. Helpointa on antaa Shellyn jakaa se itse.

### Shellystä (suositus)

Shellyyn tehdään kaksi skriptiä:

- `uponor-clean-app` on pieni latainsivu. Se käynnistyy Shellyn mukana ja vie muistia noin 2 kt (huippu alle 4 kt).
- `uponor-clean-app-data` ja `uponor-clean-app-data2` ovat itse sovellus pakattuna (yhteensä noin 96 000 merkkiä, enintään 49 000 merkkiä skriptiä kohden). Niitä ei käynnistetä koskaan, vaan ne ovat pelkkä varasto. Jos sovellus kasvaa, se jatkuu skripteissä `-data3` jne.

Helpointa on antaa sovelluksen tehdä skriptit itse. Ne voi tehdä myös Shellyn web-käyttöliittymässä tai Python-työkalulla. Mikään tapa ei koske tunnistusskriptiin. Nimien pitää olla tarkalleen nämä, koska latainsivu etsii sovelluksen nimellä ja sovellus erottaa tunnistusskriptin nimen perusteella.

#### Sovelluksen asetuksista (helpoin)

1. Lataa `app/uponor-clean-app.html` GitHubista koneelle ja avaa se selaimella (Chrome, Edge, Firefox tai Safari).
2. Anna Shellyn osoite ja yhdistä.
3. Avaa asetukset (rataskuvake) ja paina **Asenna Shellyyn**.

Sovellus tallentaa itsensä Shellyyn, käynnistää latainsivun ja näyttää sovelluksen osoitteen. Ennen kirjoittamista se tarkistaa, että Shellyyn jää vähintään 100 kt vapaata tilaa (ks. [Tila ja Shellyn firmware-päivitykset](#tila-ja-shellyn-firmware-päivitykset)), ja lopuksi se lukee kirjoittamansa skriptit takaisin ja vertaa ne. Asetuksissa näkyy myös, mikä versio Shellyssä on.

Uusi versio asennetaan samoin: avaa se koneella ja paina **Päivitä Shellyyn**. Asennus onnistuu myös Home Assistantin kautta avatusta sovelluksesta.

#### Web-käyttöliittymästä

1. Avaa Shellyn web-käyttöliittymä (`http://<shellyn-ip>/`), avaa **Scripts** ja valitse **Create script**. Anna nimeksi `uponor-clean-app-data`.
2. Avaa GitHubissa tiedosto `app/uponor-clean-app-data.txt`, valitse **Raw**, kopioi koko sisältö (Ctrl+A, Ctrl+C), liitä se editoriin ja tallenna (levykekuvake). Tiedosto on enintään 49 000 merkkiä, joten se mahtuu editoriin (enintään 50 000 merkkiä). Tee samoin skripti `uponor-clean-app-data2` tiedostosta `uponor-clean-app-data2.txt` (ja `-data3` jne., jos sellaisia on). **Älä käynnistä tätä skriptiä äläkä ota sille käyttöön Run on startup -asetusta**: se on pakattua dataa eikä ohjelmakoodia.
3. Palaa **Scripts**-sivulle, valitse **Create script** ja anna nimeksi `uponor-clean-app`.
4. Liitä editoriin tiedoston `app/uponor_clean_app_loader.js` sisältö samalla tavalla, tallenna ja käynnistä (**Start**). Konsoliin tulee rivi `Uponor Clean app: http://<shelly>/script/<id>/app`.
5. Palaa **Scripts**-sivulle ja ota `uponor-clean-app`-skriptille käyttöön **Run on startup**.

Kun sovellus päivittyy, poista vanha `uponor-clean-app-data` (ja mahdolliset `-data2`, `-data3`) ja tee uusi kohtien 1–2 mukaan. Latainsivua ei yleensä tarvitse päivittää.

#### Python-työkalulla

```
python3 shelly/tools/sovellus_shellyyn.py 192.168.0.102            # salasanan kanssa: --salasana SALASANA
```

Työkalu tekee skriptit, vertaa ne laitteelta luettuun ja käynnistää latainsivun. Kuten sovellus, se poistaa päivityksessä ensin vanhat data-skriptit ja jättää Shellyyn vähintään 100 kt vapaata tilaa. Kun sovellus päivittyy, aja työkalu uudelleen. `--poista` poistaa sovelluksen skriptit.

#### Sovelluksen osoite

Sen jälkeen sovellus aukeaa millä tahansa kotiverkon laitteella, myös puhelimella, osoitteesta `http://<shellyn-ip>/script/<id>/app`, esim. `http://192.168.0.102/script/3/app`. `<id>` on `uponor-clean-app`-skriptin numero (Scripts-listan oikeassa reunassa, esim. `script:3`), ja koko osoite näkyy sovelluksen asetuksissa, skriptin konsolissa ja työkalun tulosteessa. Kirjoita alkuun `http://`. Shellyn osoitetta ei kysytä, koska sivu tulee Shellyltä. Home Assistantia, muuta palvelinta tai internetyhteyttä ei tarvita. Puhelimessa sivun voi lisätä aloitusnäytölle.

#### Päivitys ja poisto

Sovellusta päivitettäessä vanha poistetaan ja uusi tehdään tilalle. **Päivitä Shellyyn** poistaa ensin vanhat `uponor-clean-app-data`-skriptit ja kirjoittaa sitten uudet, joten Shellyssä ei ole kahta versiota yhtä aikaa. Latainsivu `uponor-clean-app` jää paikalleen ja pitää numeronsa, joten sovelluksen osoite ja puhelimen kirjanmerkki eivät muutu.

Jos asennus keskeytyy esimerkiksi yhteyskatkon takia, Shellyyn voi jäädä keskeneräinen sovellus, eikä sen osoite silloin aukea. Paina painiketta uudelleen, niin asennus tehdään alusta. Shellyn tiedostojärjestelmä voi vastata hitaasti heti ison skriptin poiston jälkeen, joten asennus odottaa vastauksia 30 sekuntia.

**Poista Shellystä** asetuksissa (painetaan kahdesti) tai `sovellus_shellyyn.py <ip> --poista` poistaa sovelluksen skriptit. Tunnistusskripti jää paikalleen.

#### Tila ja Shellyn firmware-päivitykset

Skriptit ovat samassa tiedostojärjestelmässä kuin Shellyn omat tiedostot ja asetukset. Testilaitteessa (Shelly Mini EM Gen4, firmware 2.2.0) tiedostojärjestelmä on 768 kt, ja sovelluksen (1.6.5, 97 kt) ja skriptin 3.1.0 kanssa vapaata on noin 104 kt.

Shelly ei kerro, paljonko vapaata tilaa firmware-päivitys tarvitsee. Shellyn ESP32-laitteiden firmware perustuu Mongoose OS:ään (siksi esim. [mgos32-to-tasmota32](https://github.com/tasmota/mgos32-to-tasmota32) toimii sen päivitysmekanismilla); Gen4:n osalta tätä ei ole varmistettu. Mongoose OS:n [ohjeen](https://mongoose-os.com/docs/mongoose-os/userguide/ota.md) mukaan päivitys kirjoittaa uuden firmwaren ja sen tiedostojärjestelmän erilliseen osioon ja siirtää sinne käyttäjän tiedostot, kuten skriptit. Jos jokin vaihe epäonnistuu, päivitys keskeytyy ja vanha firmware jää käyttöön. Käyttäjän tiedostojen pitää siis mahtua uuden firmwaren tiedostojärjestelmään.

Siksi sovellus ja työkalu jättävät aina vähintään 100 kt vapaaksi. Raja on varmuusvara, ei Shellyn ilmoittama luku. Jos firmware-päivitys silti epäonnistuu, poista sovellus Shellystä, päivitä firmware ja asenna sovellus uudelleen.

### Muut tavat

1. **Tiedostona**: lataa `app/uponor-clean-app.html` koneelle ja avaa se selaimella. Puhelimessa tiedoston avaaminen riippuu selaimesta, joten puhelimella kannattaa käyttää Shellyn osoitetta.
2. **Home Assistantin kautta**: kopioi tiedosto Home Assistantin kansioon `/config/www/` (kuten kortti). Sovellus aukeaa kotiverkossa osoitteesta `http://homeassistant.local:8123/local/uponor-clean-app.html`. Home Assistant vain jakaa tiedoston; tiedot tulevat suoraan Shellystä.
3. **Muulta kotiverkon palvelimelta** `http://`-osoitteesta (esim. NAS).

Näin avattuna sovellus kysyy ensimmäisellä kerralla Shellyn osoitteen (esim. `192.168.0.102`). Osoitteen voi antaa myös linkissä: `uponor-clean-app.html?host=192.168.0.102`. Sovellus muistaa sen samassa selaimessa. Kielen voi valita linkissä `&lang=fi` tai `&lang=en`.

`https://`-osoitteesta (esim. GitHub Pages, Home Assistantin etäyhteys tai keskustelusovelluksen esikatselu) avattu sivu ei saa yhteyttä. Selain estää salatulta sivulta salaamattoman `ws://`-yhteyden, eikä Shellyssä ole salattua paikallista yhteyttä. Sovellus kertoo tästä.

**Kodin ulkopuolelta** sovellus toimii VPN-yhteydellä kotiverkkoon. Shellyn pilven kautta tiedot eivät tule: pilven rajapinnalla ei voi lukea skriptin tilaa eikä tehohistoriaa.

**Pidä sovellus auki vain yhdessä paikassa kerrallaan.** Shelly ottaa vastaan vain muutaman WebSocket-yhteyden kerrallaan, ja uusi yhteys sulkee jonkin vanhan, usein Home Assistantin (sen Uponor-entiteetit ovat silloin 1–3 s tilassa unavailable, ks. [`shelly-rajoitteet.md`](shelly-rajoitteet.md)). Siksi sovellus sulkee yhteytensä, kun sen sivu on ollut minuutin taustalla, ja yhdistää uudelleen, kun sivu tulee näkyviin. Silloin se hakee vain puuttuvat minuutit.

## Salasana

Jos Shellyssä on salasana, sovellus pyytää sen. Tunnistus on Shellyn digest-tunnistus (SHA-256). Kun valitset *Muista salasana tällä laitteella*, selaimeen tallentuu salasanasta laskettu tiiviste, ei itse salasanaa. Tiivisteellä pääsee kuitenkin Shellyyn, joten älä valitse muistamista yhteiskäyttöisellä koneella.

Salasanatoiminto on testattu Shelly-jäljitelmällä, joka toimii Shellyn ohjeen mukaan. Oikeassa laitteessa tätä ei ole kokeiltu, koska testilaitteessa ei ole salasanaa.

## Miten sovellus toimii

Kaikki kulkee Shellyn WebSocket-rajapinnan kautta (`ws://<shelly>/rpc`):

| Tieto | RPC-kutsu | Väli |
| --- | --- | --- |
| Skripti | `Script.List` (nimi alkaa `uponor-clean`, ei sovelluksen omat skriptit) | yhteyden alussa |
| Skriptin tila | `Script.Eval` → `JSON.stringify(stateObject())` | 6 s ja tapahtuman jälkeen |
| Teho ja jännite | `EM1.GetStatus` tai Shellyn lähettämä `NotifyStatus` | 3 s |
| Tapahtumat | skriptin `uponor`-tapahtumat (`NotifyEvent`) | heti |
| Tehohistoria | `EM1Data.GetData` (minuuttitiedot: energia, pienin ja suurin teho, jännite) | avattaessa 7 vrk, sitten minuutin välein uudet; yhteyskatkon jälkeen vain puuttuvat minuutit |
| Energiamittari | `EM1Data.GetStatus` (`total_act_energy`) | minuutin välein |
| Skriptin komponentit | `KVS.Get` → `uc_vc` (kemikaalin ja lietelaskurin syöttö `Number.Set`-kutsulla) | yhteyden alussa |

Skriptin tilakysely `http://<shelly>/script/<id>/state` ei kelpaa selaimelle: Shelly vastaa 503, jos HTTP-kyselyssä on toisen sivun `Origin`-otsake (ks. [`shelly-rajoitteet.md`](shelly-rajoitteet.md)). Siksi sovellus lukee saman tilan `Script.Eval`-kutsulla. Skriptiin ei tarvittu muutoksia; funktion `stateObject()` nimi on nyt sovitun rajapinnan osa.

Minuutin teho lasketaan minuutin pienimmästä ja suurimmasta tehosta. Shellyn minuuttienergia on porrastettu noin 0,207 Wh:n askeliin, joten siitä laskettu keskiteho hyppisi 12,4 W:n portain (ks. [`shelly-rajoitteet.md`](shelly-rajoitteet.md)). Jos teho muuttui kesken minuutin, käytetään energiasta laskettua keskiarvoa pienimmän ja suurimman tehon välissä. Teho normalisoidaan kaavalla (P − 4) · (230 / U)² + 4, kun P on yli 10 W.

Shellyn jakamana latainsivu hakee pakatun sovelluksen samasta osoitteesta `Script.GetCode`-kyselyillä, purkaa sen selaimessa ja avaa sen. Kyselyt menevät samaan osoitteeseen kuin sivu, joten `Origin`-rajoite ei koske niitä.

Kuva-näkymä on Home Assistant -kortti `ha-card/uponor-clean-card.js` sellaisenaan. `app/tools/build_app.js` lisää sen sovellukseen (tiivistettynä, jos terser on asennettu: `npm install --no-save terser@5.31.6`) ja tekee pakatut tiedostot uudelleen. Sovellus antaa kortille Home Assistantin tilalle pienen sovittimen: skriptin tila entiteetteinä, niiden historia selaimen muistista, tehohistoria ja energiamittari Shellystä sekä `number.set_value` Shellyn `Number.Set`-kutsuna skriptin komponenteille.

Menneet vaiheet päättelee `app/history_from_power.js`, jonka `build_app.js` lisää sovellukseen samalla tavalla. Selain muistaa, milloin se on ollut yhteydessä Shellyyn: ne ajat se näyttää skriptin vaiheina ja muut ajat minuuttitehoista päätellyinä. Panoslaskurin historia lasketaan yhdistetyn vaihesarjan ulospumppauksista (vähintään 700 s, panos 780 s ulospumppauksen alusta).

**Asenna Shellyyn** tallentaa sivun sellaisena kuin selain sen latasi (`document.documentElement.outerHTML` ennen kuin skripti muuttaa sivua), pakkaa sen selaimessa (gzip ja base64, 76 merkin rivit) ja kirjoittaa sen WebSocketin kautta `Script.PutCode`-kutsuilla 1 024 merkin paloina. Latainsivun koodi on sovelluksen sisällä samana kuin tiedostossa `app/uponor_clean_app_loader.js`.

Tapahtumaloki alkaa, kun sovellus avataan: skriptin tapahtumia Shelly ei tallenna.

## Demo

[Verkkodemo](https://fraatti.github.io/uponor-clean-shelly/demo/) on sama sovellus ilman Shellyä. Sen tiedot ovat oikean puhdistamon tallennettua dataa lokakuulta 2026 (Home Assistantin historia, noin 10 vuorokautta): teho ja jännite sekä v3-skriptin tila ja tapahtumat, jotka saatiin ajamalla skripti Shelly-jäljitelmässä samalla teholla. Ajat on siirretty kokonaisin vuorokausin tähän päivään, joten kellonajat ovat tallennettuja ja tiedot etenevät reaaliajassa. Takana on viikon tehohistoria ja edessä vähintään vuorokausi. Kemikaalin ja lietelaskurin syöttö toimii vain sivulla, ja Asenna Shellyyn -osio on piilotettu.

Demon tekee `app/tools/build_demo.js`. Sivu `demo/index.html` on sovellus, jonka eteen on lisätty `demo/data.js` ja demo-Shelly `app/demo_shelly.js`. Demo-Shelly vastaa sovelluksen WebSocket-kutsuihin osoitteessa `demo`. Sovellukseen tehdään yksi muutos: https-tarkistus päästää `demo`-osoitteen läpi, koska GitHub Pages on https. `tools/build_app.js` päivittää sivun aina, kun sovellus rakennetaan. Datan voi tehdä uudelleen Home Assistantin historiavedoksesta, jossa on Shellyn teho ja jännite (noin 2 min):

```
node app/tools/build_demo.js --data test/data/history__11_.csv
node test/demo_test.js
```

Dataan tulevat vain luvut: ei entiteettien nimiä, laitetunnusta eikä osoitteita.

## Testaus ilman laitetta

`test/shelly_ws_mock.js` ajaa oikeaa v3-skriptiä Shelly-jäljitelmässä simuloidun puhdistamon päällä ja vastaa samoihin WebSocket-kutsuihin kuin Shelly:

```
node test/shelly_ws_mock.js --port 8098 --days 3
# avaa app/uponor-clean-app.html?host=127.0.0.1:8098
node test/shelly_ws_mock.js --port 8097 --days 1 --password salainen   # salasanan kanssa
```

Jäljitelmä simuloi ensin annetun määrän vuorokausia (noin 10 s vuorokautta kohden) ja jatkaa sitten reaaliajassa.

Jäljitelmä osaa myös tallentaa skriptejä ja vastata niiden HTTP-osoitteisiin, joten Shellyyn asennusta voi kokeilla sillä:

```
python3 shelly/tools/sovellus_shellyyn.py 127.0.0.1:8098
# avaa http://127.0.0.1:8098/script/<id>/app
```

`test/app_picture_test.js` kokeilee Kuva-näkymää: kortti, vaihe, tehohistoria, energia, minuuttitehoista päätellyt vaiheet ja panokset, selaimen muistama historia, kemikaalin ja lietelaskurin syöttö sekä kielen vaihto.

`test/history_from_power_test.js` vertaa minuuttitehoista päätellyjä vaiheita simulaattorin oikeisiin vaiheisiin neljässä tilanteessa (tavallinen käyttö, vilkas käyttö, loma-ohjelma, sähkökatko ja tukkeutunut poistoputki). Minuuttitiedot tehdään kuten Shellyssä (`test/em1_minutes.js`: pienin ja suurin teho, energia 0,2072 Wh:n askelin, 237 V).

`test/demo_test.js` kokeilee demoa: yhteys demo-Shellyyn, skriptin tila tähän päivään siirrettynä, viikon tehohistoria, Kuva-näkymän aikajana, kemikaalin syöttö, Tiedot-näkymä ja englanninkielinen sivu puhelimen leveydellä.

`test/app_install_test.js` kokeilee Asenna Shellyyn -painiketta jäljitelmää vastaan Playwrightilla: asennus tiedostosta, Shellyn jakaman sovelluksen avaaminen, monen osan asennus, Python-työkalu, liian vähäinen tila ja kolme käynnissä olevaa skriptiä.
