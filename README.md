# Asuinrakennuskanta postinumeroittain ja kunnittain / Residential building stock in Finland by postcode and municipality

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25397758.svg)](https://doi.org/10.5281/zenodo.25397758)

[Suomeksi](#suomeksi) · [In English](#in-english)

## Suomeksi

### Mikä tämä on

Kaksi CSV-tiedostoa Suomen asuinrakennuksista: yksi rivi postinumeroa kohden ja yksi rivi kuntaa kohden. Jokaiselle alueelle on laskettu pientalojen, kerrostalojen ja vapaa-ajan asuinrakennusten määrä, asuntojen määrä, valmistumisvuoden mediaani, rakennukset ja asunnot valmistumisjaksoittain sekä rakennusten lämmitysenergian lähde.

Tiedot on koostettu rakennusrekisterin avoimesta datasta. Rekisterin tilanne: 18.12.2026.

Interaktiivinen versio, jossa alueen voi hakea postinumerolla tai kunnalla: https://osoiteraportti.fi/rakennuskanta

### Kattavuus

| Tiedosto | Rivejä | Sisältö |
|---|---|---|
| `data/residential_buildings_by_postcode.csv` | 2 987 | postinumerot, joilla on vähintään 5 asuinrakennusta |
| `data/residential_buildings_by_municipality.csv` | 308 | kaikki kunnat (kuntajako 2026), myös Ahvenanmaa |

Kuntatiedostossa on yhteensä 1 411 179 asuinrakennusta (1 341 648 pientaloa ja 69 531 kerrostaloa), 3 424 188 asuntoa ja 473 617 vapaa-ajan asuinrakennusta. Postinumerotiedostossa on 33 asuinrakennusta vähemmän: ne sijaitsevat postinumeroalueilla, joilla asuinrakennuksia on alle viisi, tai niiden osoitteesta puuttuu postinumero.

### Havaintoja tiedostoista

- Asunnoista 49,0 % on rakennuksissa, jotka valmistuivat ennen vuotta 1980. Eniten asuntoja on vuosina 1960–1979 valmistuneissa rakennuksissa (28,1 %). Osuudet on laskettu 3 403 517 asunnosta, joiden rakennuksen valmistumisvuosi on tiedossa.
- Kuntien asuinrakennusten valmistumisvuoden mediaani vaihtelee vuodesta 1949 (Punkalaidun) vuoteen 1998 (Liminka).
- Kunnista, joissa on yli 5 000 asuntoa (126 kuntaa), vanhin rakennuskanta on Kemiönsaaressa (mediaani 1955) ja Kokemäellä (1956), uusin Kempeleessä (1997) ja Espoossa (1994).

### Miten tiedot on tehty

1. Mukaan otetaan rakennukset, joiden käyttötarkoitus avoimessa rakennusluokituksessa on Pientalo, Kerrostalo tai Vapaa-ajan asuinrakennus ja joilla on vähintään yksi nimetty katuosoite.
2. Rekisterissä puretuksi merkityt rakennukset jätetään pois.
3. Rakennus kohdistetaan osoitteensa postinumeroon ja kuntaan. Tässä aineistossa yhdelläkään rakennuksella ei ollut osoitteita kahdessa postinumerossa tai kahdessa kunnassa.
4. Valmistumisvuosi on rakennuksen valmistumispäivän vuosi. Vuodet 1600–2026 hyväksytään; muut käsitellään puuttuvina.
5. Lämmitys tarkoittaa rekisteriin merkittyä rakennuksen lämmitysenergian lähdettä. Lämmitysluokat lasketaan vain asuinrakennuksista (pientalot ja kerrostalot), ei vapaa-ajan asuinrakennuksista.

### Sarakkeet

Molemmissa tiedostoissa on samat lukusarakkeet. Postinumerotiedostossa on lisäksi postinumero, postitoimipaikka ja kunnan osuus; kuntatiedostossa kunnan nimi ruotsiksi.

| Sarake (en) | Nimi suomeksi | Kuvaus |
|---|---|---|
| `postcode` | postinumero | Postinumero (5 numeroa, etunollat säilytetty). |
| `postal_office` | postitoimipaikka | Postitoimipaikan nimi suomeksi (postinumeron osoitteissa yleisin). |
| `postal_office_sv` | postitoimipaikka_ruotsiksi | Postitoimipaikan nimi ruotsiksi, jos osoitetiedoissa on eri ruotsinkielinen nimi; muuten tyhjä. |
| `municipality_code` | kuntanumero | Kolminumeroinen kuntanumero. Postinumerotiedostossa se kunta, jossa on suurin osa lasketuista rakennuksista. |
| `municipality_name` | kunta | Kunnan nimi suomeksi (virallinen nimi; Maarianhaminalla kaksikielinen muoto). |
| `municipality_name_sv` | kunta_ruotsiksi | Kunnan nimi ruotsiksi. |
| `municipality_share_pct` | kunnan_osuus_pct | Osuus postinumeron lasketuista rakennuksista (pientalot, kerrostalot ja vapaa-ajan asuinrakennukset), jotka ovat kunnassa municipality_code, prosentteina, 1 desimaali. Alle 100 tarkoittaa, että postinumeroalue ulottuu useampaan kuntaan. |
| `small_houses` | pientalot | Rakennukset luokassa "Pientalo" (omakoti-, pari- ja rivitalot). |
| `apartment_buildings` | kerrostalot | Rakennukset luokassa "Kerrostalo". |
| `residential_buildings` | asuinrakennukset | pientalot + kerrostalot. Vapaa-ajan asuinrakennukset eivät sisälly. |
| `holiday_homes` | vapaa_ajan_asuinrakennukset | Rakennukset luokassa "Vapaa-ajan asuinrakennus". Lasketaan vain tähän sarakkeeseen. |
| `dwellings` | asunnot | Asuinrakennusten asunnot: rekisteriin merkitty asuntojen lukumäärä; pientalo, jolta luku puuttuu, lasketaan yhdeksi asunnoksi, kerrostalo, jolta luku puuttuu, nollaksi. |
| `small_houses_without_dwelling_count` | pientalot_ilman_asuntomaaraa | Pientalot, joilta asuntojen lukumäärä puuttuu (kukin laskettu yhdeksi asunnoksi). |
| `apartment_buildings_without_dwelling_count` | kerrostalot_ilman_asuntomaaraa | Kerrostalot, joilta asuntojen lukumäärä puuttuu (eivät kasvata asuntojen määrää). |
| `median_completion_year` | valmistumisvuoden_mediaani | Asuinrakennusten valmistumisvuoden mediaani niistä, joilla vuosi on tiedossa. Parillisella määrällä ylempi kahdesta keskimmäisestä. |
| `buildings_with_completion_year` | rakennukset_joilla_valmistumisvuosi | Asuinrakennukset, joilla on käyttökelpoinen valmistumisvuosi (1600–2026). Mediaanin ja jaksosarakkeiden pohja. |
| `buildings_before_1940` | rakennukset_ennen_1940 | Asuinrakennukset, jotka valmistuivat ennen vuotta 1940. |
| `buildings_1940_1959` | rakennukset_1940_1959 | Asuinrakennukset, jotka valmistuivat 1940–1959. |
| `buildings_1960_1979` | rakennukset_1960_1979 | Asuinrakennukset, jotka valmistuivat 1960–1979. |
| `buildings_1980_1999` | rakennukset_1980_1999 | Asuinrakennukset, jotka valmistuivat 1980–1999. |
| `buildings_2000_2009` | rakennukset_2000_2009 | Asuinrakennukset, jotka valmistuivat 2000–2009. |
| `buildings_2010_or_later` | rakennukset_2010_jalkeen | Asuinrakennukset, jotka valmistuivat 2010 tai myöhemmin. |
| `dwellings_before_1940` | asunnot_ennen_1940 | Asunnot asuinrakennuksissa, jotka valmistuivat ennen vuotta 1940. |
| `dwellings_1940_1959` | asunnot_1940_1959 | Asunnot asuinrakennuksissa, jotka valmistuivat 1940–1959. |
| `dwellings_1960_1979` | asunnot_1960_1979 | Asunnot asuinrakennuksissa, jotka valmistuivat 1960–1979. |
| `dwellings_1980_1999` | asunnot_1980_1999 | Asunnot asuinrakennuksissa, jotka valmistuivat 1980–1999. |
| `dwellings_2000_2009` | asunnot_2000_2009 | Asunnot asuinrakennuksissa, jotka valmistuivat 2000–2009. |
| `dwellings_2010_or_later` | asunnot_2010_jalkeen | Asunnot asuinrakennuksissa, jotka valmistuivat 2010 tai myöhemmin. |
| `heating_district` | lammitys_kaukolampo | Asuinrakennukset, joiden lämmitysenergian lähde on kauko- tai aluelämpö (koodi 01). |
| `heating_electricity` | lammitys_sahko | Asuinrakennukset, joiden lämmitysenergian lähde on sähkö (04). |
| `heating_oil` | lammitys_oljy | Asuinrakennukset, joiden lämmitysenergian lähde on kevyt tai raskas polttoöljy (02, 03). |
| `heating_ground_source_or_heat_pump` | lammitys_maalampo_tai_lampopumppu | Asuinrakennukset, joiden lämmitysenergian lähde on maalämpö tai lämpöpumppu (09, 11, 1101–1104; myös aurinkoenergia 10). |
| `heating_wood_or_peat` | lammitys_puu_tai_turve | Asuinrakennukset, joiden lämmitysenergian lähde on puu tai turve (07, 08). |
| `heating_other` | lammitys_muu | Asuinrakennukset, joiden lämmitysenergian lähde on kaasu, kivihiili tai muu (05, 06, 99). |
| `heating_unknown` | lammitys_ei_tietoa | Asuinrakennukset, joilta lämmitysenergian lähde puuttuu. |

Jaksosarakkeiden summa on `buildings_with_completion_year`. Lämmityssarakkeiden summa (myös `heating_unknown`) on `residential_buildings`.

### Rajoitukset

- Tiedot ovat sellaisia kuin ne on rekisteriin kirjattu. Rakennusrekisterin tiedot eivät ole julkisesti luotettavia.
- Lämmitysenergian lähde on usein kirjattu rakennusluvan yhteydessä. Myöhempi muutos, esimerkiksi öljystä lämpöpumppuun, ei välttämättä näy rekisterissä.
- Rakennukset, joilla ei ole nimettyä katuosoitetta, puuttuvat. Tämä koskee erityisesti osaa vapaa-ajan asuinrakennuksista.
- Asuntojen määrä on rekisteriin merkitty luku. Jos se puuttuu, pientalo lasketaan yhdeksi asunnoksi ja kerrostalo nollaksi. Näiden rakennusten määrä on omissa sarakkeissaan.
- Postinumeroalue voi ulottua useaan kuntaan. `municipality_code` on kunta, jossa on suurin osa alueen rakennuksista; `municipality_share_pct` kertoo osuuden.
- Postinumerotiedoston paikannimi on postitoimipaikka (esim. Helsinki), ei kaupunginosan tai kylän nimi.
- Valmistumisvuoden mediaani on rakennusten, ei asuntojen, mediaani.

### Päivitys

Tämä on päivätty poiminta (rekisterin tilanne 18.12.2026). Uudet poiminnat julkaistaan uusina, päivättyinä versioina. Sarakkeiden nimet pysyvät samoina.

### Lisenssi ja lähde

Tiedostot: Osoiteraportti (BSI OÜ), lisenssi Creative Commons Nimeä 4.0 Kansainvälinen (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/deed.fi

Aineisto perustuu Suomen ympäristökeskuksen avoimeen dataan: Rakennetun ympäristön tietojärjestelmän rakennustiedot ja rakennusten osoitetiedot. Lähde: Syke Ryhti. Lisenssi CC BY 4.0. Tiedostoja on muokattu: rakennuskohtaiset tiedot on koostettu alueittain yllä kuvatulla tavalla.

### Viittaaminen

Osoiteraportti (BSI OÜ) (2026). Asuinrakennuskanta postinumeroittain ja kunnittain, versio 2026-12-18. https://osoiteraportti.fi/rakennuskanta

Koneluettava viittaustieto on tiedostossa `CITATION.cff`.

### Yhteystiedot

info@osoiteraportti.fi

---

## In English

### What this is

Two CSV files on Finland's residential buildings: one row per postcode and one row per municipality. For each area they give the number of small houses, apartment buildings and holiday homes, the number of dwellings, the median completion year, buildings and dwellings by construction period, and the main heating energy source of the buildings.

The figures are aggregated from the open data of the Finnish building register. Register data as of 18 December 2026.

Interactive version, searchable by postcode or municipality (in Finnish): https://osoiteraportti.fi/rakennuskanta

### Coverage

| File | Rows | Content |
|---|---|---|
| `data/residential_buildings_by_postcode.csv` | 2,987 | postcodes with at least 5 residential buildings |
| `data/residential_buildings_by_municipality.csv` | 308 | all municipalities (2026 division), including Åland |

The municipality file totals 1,411,179 residential buildings (1,341,648 small houses and 69,531 apartment buildings), 3,424,188 dwellings and 473,617 holiday homes. The postcode file has 33 fewer residential buildings: they are in postcode areas with fewer than five residential buildings, or their address has no postcode.

### Observations from the files

- 49.0% of dwellings are in buildings completed before 1980. The largest share, 28.1%, is in buildings completed 1960 to 1979. Shares are of the 3,403,517 dwellings whose building has a known completion year.
- The median completion year of residential buildings ranges by municipality from 1949 (Punkalaidun) to 1998 (Liminka).
- Among the 126 municipalities with more than 5,000 dwellings, the oldest stock is in Kemiönsaari (median 1955) and Kokemäki (1956), the newest in Kempele (1997) and Espoo (1994).

### How it was made

1. Buildings are included if their class in the open building classification is Pientalo (small residential building), Kerrostalo (apartment building) or Vapaa-ajan asuinrakennus (holiday home), and they have at least one named street address.
2. Buildings marked as demolished in the register are excluded.
3. Each building is assigned to the postcode and municipality of its address. In this release no building had addresses in two postcodes or two municipalities.
4. The completion year is the year of the building's completion date. Years 1600 to 2026 are accepted; others are treated as missing.
5. Heating is the building's heating energy source as recorded in the register. Heating classes cover residential buildings (small houses and apartment buildings) only, not holiday homes.

### Columns

Both files share the same numeric columns. The postcode file also has the postcode, post office and municipality share; the municipality file has the Swedish municipality name. Column names are stable across versions.

| Column | Finnish name | Description |
|---|---|---|
| `postcode` | postinumero | Postcode (5 digits, leading zeros kept). |
| `postal_office` | postitoimipaikka | Post office name in Finnish (most common for the postcode in the address data). |
| `postal_office_sv` | postitoimipaikka_ruotsiksi | Post office name in Swedish where the address data give a different Swedish name; otherwise empty. |
| `municipality_code` | kuntanumero | Three-digit municipality code. For a postcode: the municipality that holds most of the counted buildings. |
| `municipality_name` | kunta | Municipality name in Finnish (official name; bilingual form for Mariehamn). |
| `municipality_name_sv` | kunta_ruotsiksi | Municipality name in Swedish. |
| `municipality_share_pct` | kunnan_osuus_pct | Share of the postcode's counted buildings (small houses, apartment buildings and holiday homes) that are in municipality_code, in percent, 1 decimal. Below 100 means the postcode area crosses a municipal border. |
| `small_houses` | pientalot | Buildings in the class "Pientalo" (small residential buildings: detached, semi-detached and row houses). |
| `apartment_buildings` | kerrostalot | Buildings in the class "Kerrostalo" (blocks of flats). |
| `residential_buildings` | asuinrakennukset | small_houses + apartment_buildings. Holiday homes are not included. |
| `holiday_homes` | vapaa_ajan_asuinrakennukset | Buildings in the class "Vapaa-ajan asuinrakennus" (holiday homes). Counted only here; not included in any other column. |
| `dwellings` | asunnot | Dwellings in residential buildings: the recorded number of dwellings; a small house with no recorded number counts as 1, an apartment building with no recorded number as 0. |
| `small_houses_without_dwelling_count` | pientalot_ilman_asuntomaaraa | Small houses with no recorded number of dwellings (each counted as 1 dwelling). |
| `apartment_buildings_without_dwelling_count` | kerrostalot_ilman_asuntomaaraa | Apartment buildings with no recorded number of dwellings (they add 0 to dwellings). |
| `median_completion_year` | valmistumisvuoden_mediaani | Median completion year of residential buildings with a known year. With an even count, the upper of the two middle values. |
| `buildings_with_completion_year` | rakennukset_joilla_valmistumisvuosi | Residential buildings with a usable completion year (1600 to 2026). Base of the median and of the period columns. |
| `buildings_before_1940` | rakennukset_ennen_1940 | Residential buildings completed before 1940. |
| `buildings_1940_1959` | rakennukset_1940_1959 | Residential buildings completed 1940 to 1959. |
| `buildings_1960_1979` | rakennukset_1960_1979 | Residential buildings completed 1960 to 1979. |
| `buildings_1980_1999` | rakennukset_1980_1999 | Residential buildings completed 1980 to 1999. |
| `buildings_2000_2009` | rakennukset_2000_2009 | Residential buildings completed 2000 to 2009. |
| `buildings_2010_or_later` | rakennukset_2010_jalkeen | Residential buildings completed 2010 or later. |
| `dwellings_before_1940` | asunnot_ennen_1940 | Dwellings in residential buildings completed before 1940. |
| `dwellings_1940_1959` | asunnot_1940_1959 | Dwellings in residential buildings completed 1940 to 1959. |
| `dwellings_1960_1979` | asunnot_1960_1979 | Dwellings in residential buildings completed 1960 to 1979. |
| `dwellings_1980_1999` | asunnot_1980_1999 | Dwellings in residential buildings completed 1980 to 1999. |
| `dwellings_2000_2009` | asunnot_2000_2009 | Dwellings in residential buildings completed 2000 to 2009. |
| `dwellings_2010_or_later` | asunnot_2010_jalkeen | Dwellings in residential buildings completed 2010 or later. |
| `heating_district` | lammitys_kaukolampo | Residential buildings whose main heating energy source is district or area heating (code 01). |
| `heating_electricity` | lammitys_sahko | Residential buildings whose main heating energy source is electricity (04). |
| `heating_oil` | lammitys_oljy | Residential buildings whose main heating energy source is light or heavy fuel oil (02, 03). |
| `heating_ground_source_or_heat_pump` | lammitys_maalampo_tai_lampopumppu | Residential buildings whose main heating energy source is ground source heat or heat pump (09, 11, 1101 to 1104; solar 10 is also grouped here). |
| `heating_wood_or_peat` | lammitys_puu_tai_turve | Residential buildings whose main heating energy source is wood or peat (07, 08). |
| `heating_other` | lammitys_muu | Residential buildings whose main heating energy source is gas, coal or other (05, 06, 99). |
| `heating_unknown` | lammitys_ei_tietoa | Residential buildings with no recorded heating energy source. |

The period columns add up to `buildings_with_completion_year`. The heating columns, including `heating_unknown`, add up to `residential_buildings`.

### Limitations

- The data are as recorded in the register. The register data are not covered by public reliability (they are not an authoritative record).
- The heating energy source is often recorded at the building permit stage. A later change, for example from oil to a heat pump, may not appear in the register.
- Buildings without a named street address are missing. This affects some holiday homes in particular.
- The number of dwellings is the recorded figure. Where it is missing, a small house counts as one dwelling and an apartment building as zero. The number of such buildings is given in separate columns.
- A postcode area can cross municipal borders. `municipality_code` is the municipality with most of the area's buildings; `municipality_share_pct` gives the share.
- The postcode file names the post office (e.g. Helsinki), not the district or village.
- The median completion year is a median over buildings, not dwellings.

### Updates

This is a dated extract (register data as of 18 December 2026). New extracts are published as new, dated versions.

### Licence and source

Files: Osoiteraportti (BSI OÜ), licensed under Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/

Derived from open data of the Finnish Environment Institute (Syke): building data and building address data of the Built Environment Information System (Rakennetun ympäristön tietojärjestelmän rakennustiedot ja rakennusten osoitetiedot). Attribution: "Lähde: Syke Ryhti". Licence CC BY 4.0. Changes: building-level records were aggregated by area as described above.

### How to cite

Osoiteraportti (BSI OÜ) (2026). Residential building stock in Finland by postcode and municipality, version 2026-12-18. https://osoiteraportti.fi/rakennuskanta

Machine-readable citation: `CITATION.cff`. Frictionless metadata: `datapackage.json`.

### Contact

info@osoiteraportti.fi
