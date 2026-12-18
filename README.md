# Power BI Tricks

## Sisällysluettelo
- [18.12.2026 - Uutta Power BI:ssä (joulukuu 2026)](#18122026---uutta-power-bissä-joulukuu-2026)
- [17.12.2026 - Tietoturvaraportti](#17122026---tietoturvaraportti)
- [13.11.2026 - Otsikot tuomaan kontekstia visuaaleihin](#13112026---otsikot-tuomaan-kontekstia-visuaaleihin)
- [04.11.2026 - SemPy ja XMLA endpoint - semanttinen malli ohjelmallisesti](#04112026---sempy-ja-xmla-endpoint---semanttinen-malli-ohjelmallisesti)
- [29.10.2026 - Agenttipohjainen raporttikehitys](#29102026---agenttipohjainen-raporttikehitys)
- [Väri korostamaan top n arvoja UDF:n avulla](#väri-korostamaan-top-n-arvoja-udfn-avulla)
- [Väri ilmaisemaan dynaamisesti min ja max arvoja](#väri-ilmaisemaan-dynaamisesti-min-ja-max-arvoja)
- [Viivakaavion merkkien ehdollinen muotoilu](#viivakaavion-merkkien-ehdollinen-muotoilu)
- [Dynaaminen ranking RANKX-funktiolla](#dynaaminen-ranking-rankx-funktiolla)
- [Power BI Modelling MCP Server](#power-bi-modelling-mcp-server)
- [Visualisointien moderni ulkoasu](#visualisointien-moderni-ulkoasu)
- [Viivakaavion selitteet ja johtoviivat](#viivakaavion-selitteet-ja-johtoviivat)
- [Uutta Power BI:ssä (maaliskuu 2026)](#uutta-power-bissä-maaliskuu-2026)
- [Power BI -raportin esimerkkisivu](#power-bi--raportin-esimerkkisivu)
- [Uutta Power BI:ssä (helmikuu 2026) - Korttivisuaalin kategoriat ja suodatustoiminnallisuus](#uutta-power-bissä-helmikuu-2026---korttivisuaalin-kategoriat-ja-suodatustoiminnallisuus)
- [Python-visualisointi](#python-visualisointi)
- [Taulukko ja väripalkki selitteenä](#taulukko-ja-väripalkki-selitteenä)
- [Uutta Power BI:ssä (tammikuu 2026) - Porautuminen suoraan työkaluvihjeestä](#uutta-power-bissä-tammikuu-2026---porautuminen-suoraan-työkaluvihjeestä)
- [Calculation Groups - Laskentaryhmät ](#calculation-groups---laskentaryhmät)
- [Käyttäjän valinta UDF-parametrina](#käyttäjän-valinta-udf-parametrina)
- [Toinen esimerkki UDF:n käytöstä](#toinen-esimerkki-udfn-käytöstä)
- [User Defined Functions - Käyttäjän määrittelemät funktiot](#user-defined-functions---käyttäjän-määrittelemät-funktiot)
- [Dynaaminen Power BI matriisin rivien ja sarakkeiden suodatus](#dynaaminen-power-bi-matriisin-rivien-ja-sarakkeiden-suodatus)

---
### 18.12.2026 - Uutta Power BI:ssä (joulukuu 2026)

#### Pyöristetyt ja leikatut kulmat Power BI-visuaaleissa (bar, column, waterfall ja ribbon)

![](Corners.png)

---
### 17.12.2026 - Tietoturvaraportti

![](SecRep.gif)

---
### 13.11.2026 - Otsikot tuomaan kontekstia visuaaleihin

![](Konteksti.gif)

---
### 04.11.2026 - SemPy ja XMLA endpoint - semanttinen malli ohjelmallisesti
SemPy-kirjaston avulla voidaan mm.
- Lukea Power BI -malleja: Voidaan ajaa DAX-kyselyitä suoraan Python-koodissa ja tuoda PBI-mittarit ja -taulukot Pandas- tai Fabric-dataframe muotoon.
- Visualisoida tietomallien suhteet.
- Tutkia metadataa.
- Analysoida suorituskykyä.
- Käynnistää ja ajastaa mallien datapäivityksiä.

Esimerkkejä mitä mallista saadaan irti koodin avulla. Datan laatuun liittyviä tarkastuksia:
![](6%20Data%20Quality.png)

Suorityskyvyn mittauksia:
![](7%20Memory%20Analyzer.png)

Suhteiden "visualisointi":
![](8%20Relationship%20Plot.png)
---

### 29.10.2026 - Agenttipohjainen raporttikehitys
Kuvissa esimerkki 2-sivuisen raportin lopputuloksesta (yksi iteraatio). Työssä käytetty ilmaisia välineitä, kuten VS Code, Github-Copilot ja tarvittavat "kilkkeet", kuten Power BI Authoring MCP Server. 

Käytin datana Microsoftin AdventureWorks datasettia import modessa. Kaikki importin jälkeinen on pyydetty luonnollisella kielellä Github-Copilotilta, mm.: Taulujen väliset relaatiot ja niiden välisissä suhteissä käytettyjen avainten piilottaminen, 10 mittaria ja raporttisivujen korkean tason kuvaukset. Aikaa tuohon meni < 1 h.

![](Sales%20and%20Profitably%20Overview.png)

![](Product%20and%20Territory%20Analysis.png)


--- 

### Väri korostamaan top n arvoja UDF:n avulla
Tapoja tähän on useita, mutta yksi hyvä on tehdä se UDF:n avulla, jolloin ylläpitotyö helpottuu.
- Luodaan UDF, joka tässä tapauksessa saa parametrina arvon ja sen mukaan näyttää top 3 arvoille värin.
- Luodaan mittari, joka laskee top 3 arvot - tässä tapauksessa maanosan maista - ja kutsuu UDF:ää parametrin kera.
- Taulukon sarakkeeseen asetetaan taustavärin ehdollinen muotoilu, joka hyödyntää luotua mittaria.

Kuvassa esimerkki kahdesta eri lopputuloksesta. Korostus samalla värillä tai värin eri sävyillä.
![](UDF%20TopN%20colors.gif)

---

### Väri ilmaisemaan dynaamisesti min ja max arvoja
Visualisointeihin saa helposti värin korostamaan dynaamisesti minimi- ja maksimiarvoja. Ilman DAX:a! Alla esimerkki lopputuloksesta (ilman visuaalista näyttävyyttä).
![](Dynamic%20Color%20for%20min%20and%20max%20values.gif)

---

### Viivakaavion merkkien ehdollinen muotoilu
Viivakaavioiden merkkeihin ei voi kohdistaa ehdollista muotoilua suoraan kaavion asetuksista. Mutta se onnistuu kuitenkin helposti. Alla esimerkki lopputuloksesta (jonka ei ole tarkoitus olla hieno vaan havainnollistava).
![](Conditional%20formatting%20of%20markers.png)

---

### Dynaaminen ranking RANKX-funktiolla
Ratkaisussa mahdollistetaan raportin käyttäjän valita, montako topN tuotetta taulukkovisualisoinnissa näytetään.
![](Dynamic%20Ranking%20with%20RANKX.gif)

---

### Power BI Modelling MCP Server
Testasin tätä. Mittareiden kuvausten asettaminen yhdellä kerralla onnistui hienosti, kuten esim. taulujen ja niiden välisten suhteiden listaus.

Mihin tämä soveltuu? Microsoftin dokumentaation mukaan avainominaisuudet ovat:
- Natural language model editing
- Create, update, and manage tables, columns, measures, and relationships across Power BI Desktop and Fabric semantic models using conversational commands
- Bulk operations at scale
- Execute batch operations on hundreds of objects simultaneously with transaction support and error handling
- Best practice application - Evaluate and implement modeling best practices easily
- Agentic development workflows - Work with TMDL and Power BI Project files, enabling AI agents to autonomously plan and execute complex modeling tasks
- DAX query validation - Execute and validate DAX queries to test measures, troubleshoot calculations, and explore data

![](Power%20BI%20Modelling%20MCP%20Server.gif)
![](Power%20BI%20Modelling%20MCP%20Server%202.gif)

---

### Uutta Power BI:ssä (maaliskuu 2026)

#### Viivakaavion selitteet ja johtoviivat
Kun selitteet asetetaan viivojen jatkeeksi, kaavio pysyy selkeänä myös tiheällä viivamäärällä. Johtoviivat taas yhdistävät itse viivan sarjan nimeen.
![](Viivakaavio%20ja%20selitteet.png)

#### Visualisointien moderni ulkoasu
Tässä uusi esiversioasetus on laitettu asetuksista päälle ja otettu käyttöön kuvan raporttisivussa.

Ennen:
![](Teema%201.png)

Jälkeen:
![](Teema%202.png)

---

### Power BI -raportin esimerkkisivu
Raportissa on toistaiseksi hiukan hitautta. Taustalla on dataa > 50 M riviä. Korjaus rakentamalla mitaliarkkitehtuuriin kultatasolle aggregointitaulu.
![](Junat-raportti.gif)

---

### Uutta Power BI:ssä (helmikuu 2026) - Korttivisuaalin kategoriat ja suodatustoiminnallisuus
Kategoriat toimivat korttivisuaaleissa suodattimina:
![](Kategoriat%20suodattimena.gif)

---

### Python-visualisointi
Pythonilla voi luoda visualisointeja Power BI -raporteille. Alla esimerkki laatikko- ja janakaaviosta (Boxplot). Ensin pätkä koodista ja sitten itse visualisointi.

![](Py-koodi.png)

![](Py-visu.png)

---

### Taulukko ja väripalkki selitteenä
Kumpi on selkeämpi? Toiseen lisätty väripalkki selitteeksi ilmaisemaan värisävyn merkitystä.
![](Table%20visualization%20with%20color%20bar%20as%20a%20legend.png)

---

### Uutta Power BI:ssä (tammikuu 2026) - Porautuminen suoraan työkaluvihjeestä
Huom! Lievä hitaus porautumisessa johtuu todennäköisesti mallitiedoston tietomallista ja siinä olevista lukuisista kaksisuuntaisista suhteista.

Uuden toiminnallisuuden myötä raportin käyttäjä pääsee porautumaan hieman helpommin tarkemmalle tasolle tietoon.
![](DrillThrough%20from%20Tooltip.gif)

---

### Calculation Groups - Laskentaryhmät
Laskentaryhmillä saadaan mukavasti rajoitettua mittarien määrää, jolloin ylläpidosta tulee helpompaa ja datapaneeli pysyy kuosissa. Alla tästä esimerkki.

Perusmittari

![Esimerkki perusmittarista](CG%20Measure.png)

Laskentaryhmään tehty neljä eri aikalaskentaa.

![Laskentaryhmä](CG%20Model.png)

Yksittäisen laskentakohteen koodi.

![Yksittäisen laskentakohteen koodi](CG%20Code.png)

Esimerkki lopputuloksesta visualisoinnin muodossa.

![Visualitointi 1](CG1.png)

![Visualitointi 2](CG2.png)

---

### User Defined Functions - Käyttäjän määrittelemät funktiot
Esimerkkinä numeron muotoilu. Perinteinen tapa vaatii muotoilumerkkijonon tai DAX-koodia jokaiseen mittariin, johon muotoilu halutaan kohdistaa. Käyttäjän määrittelemällä funktiolla toki vaatii saman toimenpiteen, mutta koodia ei tarvitse kirjoittaa toisteisesti ja ylläpito helpottuu. Mahdolliset muutokset täytyy tehdä funktiota käytettäessä vain yhteen paikkaan.

Muotoile-kohtaan asetetaan esim. seuraava DAX-koodi.

![Measure Format](Format1.png)

UDF:n kohdalla vastaava koodi olisi seuraava, mutta muotoile-kohtaan asetetaan ainoastaan funktion nimi.

![Measure Format with UDF](Format2.png)

Käytetyn UDF-funktion koodi.

![UDF-esimerkkikoodi](Function.png)

M Sales Quantity -sarake tehty perinteisellä tavalla ja M Revenue UDF:n avulla - laskennan lopputulos on tietenkin identtinen.

![Numeron muotoilu - M Sales Quantity perinteisellä tavalla ja M Revenue UDF:n avulla](UDF.png) <br>

#### Toinen esimerkki UDF:n käytöstä
Mittarit luotu perinteisellä tavalla.

<img src="Mittarit%20p1.png" width="20%"> <img src="Mittarit%20p2.png" width="20%"> <img src="Mittarit%20p3.png" width="20%">

Vs. ratkaisu, jossa mittarit käyttävät funktiota.

![Mittarit käyttävät funktiota](Mittarit%20funktiolla.png) <br>

Laskennan lopputulokset are (tietenkin) identtisiä.

![Visualitointi - laskennan lopputuloksessa ei ole eroa](Visu.png)

#### Käyttäjän valinta UDF-parametrina
Mittari voidaan tehdä myös ottamaan käyttäjän valinta, joka toimii dynaamisena parametrina funktiolle. Huom, tässä käytetään samaa funktiota, joka on esitelty edellisessä kohdassa.
![](Mittari%20UDF%20ja%20dynaaminen%20parametri.png)

Esimerkki, miten laskenta tapahtuu dynaamisesti.
![](UDF%20Dynamic%20Parameter.gif)

---

### Dynaaminen Power BI matriisin rivien ja sarakkeiden suodatus
Lopputulos Power BI matriisin rivien ja sarakkeiden dynaamisesta suodatuksesta. Esimerkissä oleva data on Microsoftin Contoso demodataa. <br> ![GIF, joka näyttää miten raportin slicer muuttaa näkymää](Demotiedosto.gif) <br>
