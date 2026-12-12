# Suunnitelma: Autokorjaamo Hakolan verkkosivut

## Asiakas
Isän ja pojan pieni korjaamo Kauhavalla (yhteyshenkilö Pertti Hakola).

**Ongelma:** puheluissa tiedot jäävät puutteellisiksi.
**Ratkaisu:** verkkolomake, jolla asiakas lähettää huoltopyynnön. Korjaamo soittaa takaisin ja vahvistaa ajan.

## Sivut

### 1. Etusivu (`index.html`)
- Lyhyt esittely korjaamosta
- Henkilö-, paketti- ja maatalousajoneuvot
- Selvä painike "Lähetä huoltopyyntö"
- Aukioloajat: arkisin, lauantaisin sopimuksen mukaan

### 2. Palvelut ja hinnat (`palvelut.html`)
- Huollot, jarrut, renkaat, katsastuskuntoon laitto, yleiset korjaukset
- Suuntaa-antavat hinnat, esim. "alkaen X €"
- Asiakas ei antanut hintoja, joten käytä esimerkkihintoja ja merkitse ne sellaisiksi

### 3. Huoltopyyntö (`huoltopyynto.html`)

| Kenttä | Tarkistus |
|---|---|
| Rekisterinumero | Pakollinen. Sisältää kirjaimia ja numeroita, esim. ABC-123. Puhelinnumero ei kelpaa. |
| Vian kuvaus | Pakollinen, ei saa olla pelkkiä välilyöntejä |
| Nimi | Pakollinen |
| Puhelinnumero | Pakollinen, koska korjaamo soittaa takaisin |
| Sähköposti | Vapaaehtoinen. Jos täytetty, pitää näyttää sähköpostilta. |
| Toivottu päivä | Pakollinen. Ei mennyt päivä eikä sunnuntai. Lauantaista huomautus "sopimuksen mukaan". |

- Virheilmoitus näkyy kentän vieressä ja kertoo, miten virhe korjataan
- Täytetyt tiedot eivät katoa virheen takia
- Onnistumisesta selvä viesti: "Pyyntö on valmis. Soitamme ja vahvistamme ajan."
- Sähköpostilähetystä **ei tarvitse tehdä**, IT-kumppani liittää sen myöhemmin

## Ulkoasu

| Käyttö | Väri |
|---|---|
| Teksti (tumma viininpunainen) | `#3b1f2b` |
| Tausta (lämmin valkoinen) | `#fbf4ee` |
| Korostus, painikkeet (vadelmanpunainen) | `#b23a48` |

- Sama ylävalikko kaikilla sivuilla
- Toimii myös puhelimella
- Iso, helppolukuinen teksti

## Työjärjestys
1. Lue kurssin API-ohjeet (asiakasnumero `customer=4`) ja tehtävänanto
2. Tee sivujen runko ja valikko (HTML)
3. Lisää värit ja asettelu (CSS)
4. Lisää palvelut ja hinnat (API:sta, jos ohjeet niin sanovat)
5. Tee lomake
6. Lisää tarkistukset (JavaScript)
7. Testaa

## Testaa ainakin nämä
- [ ] Tyhjä lomake ei mene läpi
- [ ] Eilinen päivä antaa virheen
- [ ] Puhelinnumero rekisterikentässä antaa virheen
- [ ] Oikein täytetty lomake näyttää valmis-viestin
- [ ] Sivut toimivat kapealla näytöllä
