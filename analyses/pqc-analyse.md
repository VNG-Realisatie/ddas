# Analyse: de DDAS-API voorbereiden op quantumcomputers

Stand: 17 december 2026. Geldt voor het koppelvlak schuldhulpverlening en het koppelvlak vroegsignalering.

Dit is een analyse met voorstellen en open vragen. Zij is **geen onderdeel van de koppelvlakspecificatie** en legt niemand iets op. Wie aansluit, volgt de gepubliceerde specificatie. De analyse is gebaseerd op openbare documenten en broncode. Hoe organisaties hun systemen hebben ingericht, is niet onderzocht. Een risico-oordeel gaat dus over de techniek in de specificatie, niet over de beveiliging bij een organisatie.

## Samenvatting

Een krachtige quantumcomputer kan straks de cryptografie breken waarmee de DDAS-API verbindingen beveiligt en berichten ondertekent. Volgens het NCSC verwachten de meeste experts zo'n computer tussen 2030 en 2040 [5]. Cryptografie die daartegen bestand is, heet post-quantumcryptografie (PQC).

**Conclusie: de DDAS-API kan nu niet volledig quantumveilig worden, maar het dringendste deel kan wel beginnen.** Dat deel is de vertrouwelijkheid van de gegevens onderweg. Quantumveilige handtekeningen en certificaten moeten wachten op de standaarden waarop DDAS bouwt.

1. **Verkeer dat nu wordt onderschept, kan later leesbaar worden.** De verbinding tussen CBS en de leverancier is versleuteld met TLS. Met hybride sleuteluitwisseling in TLS 1.3 is dit risico sterk te beperken. Digikoppeling staat dat toe en het NCSC adviseert sinds december 2026 om het in te stellen. De specificatie zegt er nog niets over ([voorstel A](#voorstel-a-hybride-sleuteluitwisseling)).
2. **De nieuwe ondertekening is al grotendeels uitgewerkt.** Pull requests [ddas 30](https://github.com/VNG-Realisatie/ddas/pull/30) en [ddas-vroegsignalering 6](https://github.com/VNG-Realisatie/ddas-vroegsignalering/pull/6) brengen haar dicht bij de landelijke standaard. Deze analyse sluit daarop aan en noemt wat nog ontbreekt, vooral het verplichte tijdstip van ondertekenen ([voorstel D](#voorstel-d-aanvullingen-op-de-nieuwe-ondertekening)).
3. **Eind 2027 is een redelijke streefdatum voor die ondertekening.** Zij is nog niet quantumveilig en vermindert het risico van later ontsleutelen niet. De huidige tekst is wel onduidelijk. Stel de nieuwe tekst daarom eerder vast en begin niet pas eind 2027 ([planning](#planning-eind-2027-als-streefdatum-niet-als-begin)).
4. **Quantumveilige handtekeningen zijn nog niet toegestaan.** FSC, de signingmodule bij de API Design Rules en PKIoverheid gaan uit van klassieke algoritmes. DDAS kan hier niet zelf van afwijken.

Berichten extra versleutelen helpt nu niet tegen dit risico. De voorgeschreven methode beschermt de sleutel van het bericht met RSA-OAEP, en dat is even kwetsbaar.

## Uitleg in het kort

TLS houdt gegevens onderweg vertrouwelijk en laat systemen elkaar herkennen. Een digitale handtekening laat de ontvanger controleren wie de inhoud heeft ondertekend en of die is gewijzigd. Het zijn twee losse beschermingen, met elk een eigen planning.

| Begrip | Betekenis |
| --- | --- |
| Nu onderscheppen, later ontsleutelen | Een aanvaller bewaart versleuteld verkeer en leest het zodra hij een quantumcomputer heeft. De schade ontstaat dus met verkeer van vandaag. |
| Sleuteluitwisseling | Het begin van een TLS-verbinding, waarin beide kanten een geheime sleutel afspreken. Dit deel is kwetsbaar voor quantumcomputers. |
| Hybride sleuteluitwisseling | Een klassieke en een quantumveilige methode samen. Een aanvaller moet beide breken. Het meest gebruikt is `X25519MLKEM768`. |
| ML-KEM en ML-DSA | Quantumveilige standaarden van het Amerikaanse instituut NIST. ML-KEM is voor sleuteluitwisseling, ML-DSA voor handtekeningen. |
| mTLS | TLS waarbij beide kanten een certificaat tonen. |
| FSC | De overheidsstandaard voor het koppelen van API's. De **outway** is het FSC-onderdeel bij de afnemer, de **inway** dat bij de aanbieder. De **manager** regelt contracten en toegang. |
| JAdES | De Europese standaard voor digitale handtekeningen bij JSON-berichten. `sigD` zegt wat er is ondertekend. `crit` noemt de velden die de ontvanger moet begrijpen. |
| Digest | Een hash: een korte controlewaarde van de inhoud. Wijzigt de inhoud, dan wijzigt de digest. |
| Signingmodule, encryptiemodule | Aanvullingen op de landelijke API Design Rules (ADR) voor ondertekenen en versleutelen van berichten. Ze heten ook wel ADR-modules. |
| Wisselbaarheid (crypto-agility) | Een algoritme kunnen vervangen zonder het hele koppelvlak te herbouwen. |

Vertrouwelijkheid en echtheid vragen een andere aanpak. Een afgeluisterd bericht is achteraf niet meer te beschermen. Een verbinding of handtekening vervalsen kan pas als de quantumcomputer er is. Het PQC-migratiehandboek noemt de overstap bij handtekeningen daarom mogelijk minder urgent [1].

## Waar deze analyse over gaat

De cryptografie is in beide koppelvlakken gelijk. Daarom is er één analyse, met de verschillen erbij.

| | Schuldhulpverlening | Vroegsignalering |
| --- | --- | --- |
| Repository | [ddas](https://github.com/VNG-Realisatie/ddas) | [ddas-vroegsignalering](https://github.com/VNG-Realisatie/ddas-vroegsignalering) |
| Onderzochte stand van `main` | `9be081d`, 1 oktober 2026 | `6abe3c5`, 27 augustus 2026 |
| Nieuwste gepubliceerde versie | v1.0 | v1.2 |
| API-beschrijving (YAML) | `v1.0/DDAS-SHV.yaml` | `v1.2/DDAS-VS.yaml` |
| Nieuwe ondertekening | [PR 30](https://github.com/VNG-Realisatie/ddas/pull/30) | [PR 6](https://github.com/VNG-Realisatie/ddas-vroegsignalering/pull/6) |
| Splitsing in twee losse specificaties | [PR 29](https://github.com/VNG-Realisatie/ddas/pull/29) | [PR 5](https://github.com/VNG-Realisatie/ddas-vroegsignalering/pull/5) |

- `signing-encryptie`, `iam`, `uitgangspunten` en `overzicht` zijn in beide repository's woordelijk gelijk. `transport` verschilt alleen in twee linkteksten.
- De cryptografische delen van de YAML's zijn gelijk, met dezelfde regelnummers. Dat geldt ook voor v1.0, v1.1-draft en v1.2-draft van vroegsignalering.
- Nu staan in beide repository's nog twee YAML's, één per gegevenssoort. PR 29 en PR 5 halen die in de documentatie uit elkaar.

Verwijzingen met een regelnummer gaan naar de onderzochte stand van schuldhulpverlening. Open pull requests kunnen nog veranderen; de vergelijking is van 17 december 2026.

## 1. Waar gebruikt DDAS cryptografie?

De kolom "Quantumkwetsbaar" zegt of een quantumcomputer het onderdeel kan breken. Waar de specificatie het algoritme niet noemt, gaan we uit van de klassieke standaardinstelling.

| Nr. | Onderdeel | Wat wordt gebruikt | Quantumkwetsbaar | Vindplaats |
| --- | --- | --- | --- | --- |
| C1 | Verbinding outway (CBS) naar inway (leverancier), over internet | mTLS. Versie en sleuteluitwisseling staan niet in de specificatie | Ja, tenzij de sleuteluitwisseling al hybride is | [transport r. 7](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L7), [transport r. 18](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L18) |
| C2 | Verbindingen met en tussen de FSC Managers en de directory van RINIS | mTLS met PKIoverheid | Ja, tenzij al hybride; certificaten altijd | [overzicht](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/overzicht.png), [transport r. 16](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L16) |
| C3 | Traject client naar outway | Niet beschreven | Niet beoordeeld | [overzicht](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/overzicht.png) |
| C4 | Traject inway naar API | Niet beschreven | Niet beoordeeld | [overzicht](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/overzicht.png) |
| C5 | Interne FSC-onderdelen onderling (manager, controller, logs) | mTLS met eigen interne certificaten | Ja, tenzij al hybride | [overzicht](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/overzicht.png) |
| C6 | Certificaten voor mTLS | PKIoverheid, met OIN in het certificaat | Ja, handtekening | [transport r. 9](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L9), [iam r. 7](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/iam.md?plain=1#L7), [iam r. 11](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/iam.md?plain=1#L11) |
| C7 | Certificaat voor ondertekening | Apart PKIoverheid-certificaat | Ja, handtekening | [signing-encryptie r. 9](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/signing-encryptie.md?plain=1#L9) |
| C8 | Handtekening onder berichten | JAdES met PS256 (RSA), los van de inhoud (detached) | Ja | [signing-encryptie r. 13-14](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/signing-encryptie.md?plain=1#L13-L14), [YAML r. 7-9](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L7-L9) |
| C9 | Certificaatketen in de header | `x5c`: de hele keten gaat mee in elk bericht | Ja, en de omvang is een risico | [signing-encryptie r. 15](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/signing-encryptie.md?plain=1#L15), [YAML r. 45-63](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L45-L63) |
| C10 | Digest van de inhoud | SHA-256 volgens RFC 3230 | Nee, bruikbaar binnen het huidige profiel | [YAML r. 38-43](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L38-L43) |
| C11 | Intrekkingscontrole | OCSP of CRL; deze antwoorden zijn zelf ook ondertekend | Ja, handtekening | [signing-encryptie r. 49-57](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/signing-encryptie.md?plain=1#L49-L57), [YAML r. 45-63](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L45-L63) |
| C12 | FSC-contracten | Handtekening met RS- of ES-algoritmes, bepaald door FSC | Ja | [iam r. 15-16](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/iam.md?plain=1#L15-L16) |
| C13 | FSC-toegangstoken | Ondertekend token, gekoppeld aan het certificaat | Ja | [transport r. 11](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L11), [YAML r. 155](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L155) |
| C14 | OAuth 2.0 Client Credentials | Aparte token-URL in de YAML; beveiliging niet beschreven | Hangt af van TLS en het soort token | [YAML r. 6](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L6) en [YAML r. 24-35](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/v1.0/DDAS-SHV.yaml#L24-L35) |
| C15 | Versleuteling van berichten | Niet toegepast | Niet van toepassing | [signing-encryptie r. 58-60](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/signing-encryptie.md?plain=1#L58-L60), [uitgangspunten r. 84-94](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/uitgangspunten.md?plain=1#L84-L94) |
| C16 | Versleuteling van de verbinding na de start | Niet benoemd | Volgens het NCSC voorlopig niet in de praktijk. De voorkeur is AES-256-GCM of ChaCha20-Poly1305; AES-128-GCM is "voldoende" | Impliciet in [transport r. 7](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/transport.md?plain=1#L7) |

Ook deze onderwerpen horen bij het risico. De specificatie regelt ze niet of maar deels, en deze analyse beoordeelt ze niet:

- opslag, caches en back-ups bij verzender en ontvanger;
- opslag van geheime sleutels, en de lijst met vertrouwde rootcertificaten;
- hervatte TLS-sessies (een snellere herstart van een verbinding).

## 2. Hoe groot is het risico?

### Hoe lang moeten gegevens beschermd blijven?

| Wat | Wat we weten |
| --- | --- |
| Brongegevens bij CBS | De openbare model-DPIA's voor schuldhulpverlening én vroegsignalering [2] beschrijven het zo: CBS pseudonimiseert of versleutelt de ruwe bestanden zo snel mogelijk, nadat de nodige controles zijn gedaan. Voor maand-, kwartaal- en jaarstatistiek geldt maximaal 2,5 jaar na afloop van het verslagjaar. Voor statistiek over twee of meer jaren is dat die periode plus één jaar. Verwerkte, gepseudonimiseerde bestanden blijven langdurig bewaard, met elke drie jaar een toets. |
| Gevoeligheid | De model-DPIA's noemen onder meer het BSN, gegevens over de hulpverlening en betalingsachterstanden. Beide zeggen dat de combinatie van gegevens, afhankelijk van de situatie, indirect bijzondere persoonsgegevens kan onthullen. |
| Hoe lang een gelekt bericht schade kan doen | **Niet vastgelegd.** Een bewaartermijn geldt niet voor een aanvaller. Een BSN verandert normaal niet, waardoor oude gegevens koppelbaar blijven. Deze analyse rekent daarom met een scenario van meer dan tien jaar. |
| Hoe lang een handtekening bewijs moet leveren | **Onbekend.** De specificatie zegt niet of en hoe lang handtekeningen, certificaten en FSC-loggegevens bewaard worden. |

### Vertrouwelijkheid: kan iemand later meelezen?

De EU-routekaart noemt een toepassing "hoog risico" als openbaarmaking na tien jaar of langer nog flinke schade geeft. De toelichting uit april 2026 gebruikt gegevens die na 2035 vertrouwelijk moeten blijven als voorbeeld van een hoge impact [3]. De hele risicoscore hangt ook af van de techniek en van de moeite om over te stappen. **Ons voorlopige oordeel: hoog.** Wat schuldgegevens of vroegsignalen na tien jaar nog aan schade geven, moet per gegevensstroom worden onderbouwd. Het vaststellen is aan de verwerkingsverantwoordelijken: gemeenten en CBS.

| Onderdeel | Risico | Toelichting |
| --- | --- | --- |
| C1 outway naar inway | **Hoog** | Volledige berichten met persoonsgegevens gaan over internet. De vertrouwelijkheid hangt volgens de specificatie af van TLS. |
| C3 en C4 interne trajecten | **Niet beoordeeld** | De inhoud is dezelfde. Het risico hangt af van de inrichting, en die regelt de specificatie niet. |
| C2, C5 managers, directory, logs | Waarschijnlijk lager | Hier gaan volgens de standaard geen berichten met gegevens over. |
| C14 token-URL | Niet beoordeeld | De YAML beschrijft niet hoe een client zich daar aanmeldt. |
| C15 berichtversleuteling | Geen vangnet | Breekt de TLS-laag, dan is de inhoud direct leesbaar. |

De onderbouwing in [uitgangspunten r. 84-94](https://github.com/VNG-Realisatie/ddas/blob/9be081d65e57a5d7ebb7eb95a4e0d65b965d487f/docs/api/uitgangspunten.md?plain=1#L84-L94) ("Man-in-the-Middle niet waarschijnlijk", transport "end-to-end" versleuteld) gaat over aanvallen op het moment zelf. Voor later ontsleutelen hoeft niemand tussen de partijen te gaan zitten; meeluisteren en bewaren is genoeg. En TLS stopt bij de outway en inway, dus niet bij de eindsystemen.

### Echtheid: kan iemand zich voordoen als een ander of iets vervalsen?

Dit risico begint pas als de quantumcomputer er is, maar dan geldt het direct.

| Onderdeel | Risico | Toelichting |
| --- | --- | --- |
| C6, C11, C13 verbinding, intrekking en tokens | Nu laag, later **hoog** | Een aanvaller kan dan uit een openbaar certificaat de geheime sleutel afleiden en zich voordoen als een van de partijen. Oud verkeer is hierdoor niet te vervalsen. |
| C12 FSC-contracten | Nu laag, later **hoog** | Vervalsing tast de toegangsregeling aan. FSC controleert daarnaast ook certificaat en token, maar die zijn dan evenmin veilig. Contracten kunnen lang geldig zijn. |
| C8, C7 handtekening onder berichten, bij ontvangst | Nu laag, later hoog | Zelfde redenering als bij de verbinding. |
| C8 handtekening als bewijs achteraf | **Onbekend** | Het gekozen profiel heeft geen onafhankelijke tijdstempel. Na de komst van een quantumcomputer bewijst de handtekening alleen niet meer dat zij echt oud is. Betrouwbare vastlegging elders kan dat wel. Of dat erg is, hangt af van de onbekende bewaartermijn. |
| C10 digest | Laag | SHA-256 blijft bruikbaar. |

Echtheid is nu minder dringend, maar geen reden om te wachten met plannen. De overstap duurt lang, omdat FSC, PKIoverheid en alle partijen moeten meebewegen. Bepaal ook nu al of handtekeningen later als bewijs moeten dienen; achteraf een tijdstempel toevoegen is dan te laat.

## 3. Wie beslist waarover?

### Wat DDAS zelf kan vastleggen

- Een eis voor TLS 1.3 naast TLS 1.2, en hybride sleuteluitwisseling als norm, binnen de grenzen van Digikoppeling.
- Eisen aan de trajecten vóór de outway en achter de inway.
- Een eenduidige beschrijving van de ondertekening, binnen de ADR-module.
- Afspraken over wisselbaarheid, omvang van headers, meten en een jaarlijkse herziening.
- Of en hoe lang handtekeningen als bewijs nodig zijn.

### Wat van anderen afhangt

| Partij of standaard | Huidige stand (gecontroleerd 17 december 2026) | Gevolg voor DDAS |
| --- | --- | --- |
| **Digikoppeling** Beveiligingsstandaarden 3.0.1 (21 april 2026) [4] | TLS 1.2 verplicht voor de serviceaanbieder, TLS 1.3 aanbevolen. Algoritmes moeten bij NCSC "voldoende" of "goed" zijn. De bronverwijzing is nog NCSC 2025-05. Niets over PQC bij ondertekening. | Hybride mag nu al. Een aanbieder moet TLS 1.2 blijven ondersteunen. DDAS kan daarnaast TLS 1.3 eisen. Zie [hieronder](#digikoppeling-en-het-ncsc-lopen-niet-gelijk). |
| **NCSC** TLS-richtlijnen 2026-12 (9 december 2026) [5] | Alleen TLS 1.3 is "goed", TLS 1.3 met 1.2 is "voldoende", alleen TLS 1.2 is "uit te faseren". Hybride is "goed", klassiek (ECDHE) is "voldoende". Het advies is: configureer `X25519MLKEM768`. ML-DSA voor authenticatie in TLS wordt nog niet algemeen aanbevolen. | Dit is de basis voor voorstel A. Quantumveilige certificaten voor TLS zijn nu nog niet aan de orde. |
| **IETF** RFC 10024 (augustus 2026) [6] | De drie hybride groepen zijn nu een officiële internetstandaard (Proposed Standard), alleen voor TLS 1.3. | Het bezwaar dat de standaard nog niet af was, vervalt. |
| **FSC Core** 2.0.0 (21 april 2026) [7] | Contracten en tokens: alleen RS256/384/512 en ES256/384/512. TLS-versies staan in de regels van de FSC-groep. PQC wordt niet genoemd, ook niet in de werkversie van 3 december 2026. | DDAS volgt FSC en kan een wens indienen. |
| **FSC-groep bij RINIS** [8] | Groepen `acc-digikoppeling` en `digikoppeling` met PKIoverheid Private Root G1. | De groepsregels bepalen de TLS-eisen en het vertrouwde certificaat. |
| **OpenFSC** v2.10.1 (16 december 2026) [9] | Zie hieronder. De code ondertekent alleen met RSA of ECDSA. | Er zijn aanwijzingen dat hybride sleuteluitwisseling al werkt. Quantumveilige handtekeningen zijn er nog niet. |
| **ADR-signingmodule**, Geonovum (6 september 2024) en Logius 1.0.0 (18 juni 2026) [10] | Noemt alleen PS256. Verwijst naar JAdES v1.1.1. | DDAS volgt de module en kan een wens indienen. |
| **ETSI JAdES** v1.2.1 (juli 2024) en TS 119 312 v2.1.1 (juni 2026) [11] | JAdES staat algoritmes toe die bij IANA zijn geregistreerd. ML-DSA is dat sinds RFC 9964 (mei 2026). TS 119 312 beveelt ML-DSA aan. Waar bescherming tegen quantumcomputers nodig is, vraagt het een quantumveilige of hybride oplossing; geldigheid na 2030 is het voorbeeld. | De bouwstenen zijn er internationaal. Een afgesproken Nederlands profiel is er niet. |
| **PKIoverheid** CP 5.4 (1 juli 2026) en G4-pagina (2 september 2026) [12] | G1 Private en G3 stoppen uiterlijk november 2028. G4 is volgens Logius "voorbereid" op PQC, maar geeft nog geen quantumveilige certificaten uit. Geen datum. | Overstappen op G4 is nodig, maar maakt certificaten op zichzelf **niet** quantumveilig. |
| **ADR-encryptiemodule**, Logius 1.0.0 (18 juni 2026) [13] | Schrijft RSA-OAEP voor. Een quantumveilige methode voor JWE is nog een IETF-concept. | Berichtversleuteling is nu geen oplossing. |
| **CBS** | Beheert de client, de outway en de eigen ondertekening. De instellingen zijn voor deze analyse niet opgevraagd. | Samen met CBS inventariseren en testen. |
| **Softwareleveranciers** | Beheren inway en API. Producten, versies en netwerkinrichting zijn voor deze analyse niet opgevraagd. | Samen met leveranciers inventariseren. |

### Digikoppeling en het NCSC lopen niet gelijk

Het NCSC publiceerde op 9 december 2026 nieuwe TLS-richtlijnen en noemt versie 2025-05 verouderd. Digikoppeling 3.0.1 verplicht om aan de richtlijnen van het NCSC te voldoen, zonder versie in de regel zelf. De bronverwijzing daarbij noemt wel uitdrukkelijk 2025-05. Dat is ook zo in de werkversie van Logius die we op 17 december 2026 bekeken.

Geldt voor DDAS dan al de nieuwste versie? Er zijn twee voorschriften naast elkaar:

- **Digikoppeling Beveiligingsstandaarden** citeert 2025-05. Eerdere NCSC-versies nam Logius over met een eigen wijziging. Uit de verwijzing zelf blijkt dus niet dat zij vanzelf meebeweegt.
- **Digikoppeling REST-API 4.0.1** neemt de normatieve regels van de API Design Rules volledig over [16]. Die eisen dat je "the latest NCSC guidelines" volgt [18]. De bronvermelding daarbij noemt nog 2025-05, maar de regel zelf zegt "latest".

Deze analyse gebruikt de nieuwste versie, 2026-12, als technisch uitgangspunt. Welke versie formeel geldt, is een open vraag voor Logius als beheerder van beide standaarden. Op dat antwoord hoeft DDAS niet te wachten. Deze tabel gaat alleen over de TLS-versies die een aanbieder ondersteunt, niet over de andere instellingen:

| Wat de aanbieder biedt | Digikoppeling 3.0.1 (TLS004) | NCSC 2025-05 | NCSC 2026-12 |
| --- | --- | --- | --- |
| Alleen TLS 1.2 | Voldoet | Voldoende | **Uit te faseren** |
| TLS 1.2 en TLS 1.3 | Voldoet | Geen apart oordeel over de combinatie; los van elkaar "voldoende" en "goed" | Voldoende |
| Alleen TLS 1.3 | Voldoet niet aan TLS004 | Goed | Goed |

**Alleen de combinatie van TLS 1.2 en TLS 1.3 past bij alle drie en is niet "uit te faseren".** Daarom kan DDAS TLS 1.3 eisen zonder met Digikoppeling te botsen. "Uit te faseren" is geen direct verbod: het NCSC staat het toe waar dat nodig is voor de samenwerking tussen systemen, met een meetbare afspraak over het einde. TLS 1.2 bij de aanbieder uitzetten kan DDAS niet zelf besluiten.

### OpenFSC: aanwijzingen voor hybride, niet bewezen

OpenFSC is geschreven in Go. Go gebruikt sinds versie 1.24 standaard hybride sleuteluitwisseling, tenzij de software eigen groepen instelt [14]. In de broncode van OpenFSC v2.10.1 staat zo'n instelling niet. In de releases die we bekeken, vraagt OpenFSC vanaf v1.32.0 (augustus 2025) om Go 1.24.

De verbinding tussen outway en inway vraagt in die code standaard minimaal TLS 1.3. Tussen twee van zulke onderdelen is terugval naar TLS 1.2 dus niet te verwachten, wel terugval naar klassiek TLS 1.3. Digikoppeling (TLS004) vraagt van een aanbieder ook ondersteuning van TLS 1.2. Hoe die twee samengaan, is een open vraag voor de beheerders van de groep en de standaard.

Dit zijn aanwijzingen uit openbare broncode en documentatie, **geen bewijs**. Het zegt niets over een omgeving waarin OpenFSC draait, of over andere producten.

Ondersteunt één kant geen hybride, dan kiest TLS in de normale onderhandeling een klassieke methode die beide kanten kennen. De verbinding werkt dan gewoon. Maak daarom meetbaar welke bescherming is gekozen. Een gateway of firewall die TLS zelf afhandelt, kan de uitkomst ook veranderen.

### Termijnen: voor wie, en plicht of streven?

| Bron | Termijn | Voor wie | Status |
| --- | --- | --- | --- |
| EU-routekaart 1.1 (11 juni 2025), met toelichting van 15 april 2026 [3] | Hoog risico uiterlijk eind 2030, middelhoog eind 2035 | Lidstaten | Aanbeveling, niet bindend. De termijnen gelden voor het gebruik, dus producten en standaarden moeten eerder klaar zijn |
| Rijksbrede Quantumstrategie (oktober 2026) [15] | Eind 2027: maatregelen tegen later ontsleutelen waar nodig, en een (concept)migratieplan. Eind 2030: hoog risico klaar. Eind 2035: middelhoog klaar | Rijksoverheidsorganisaties | Streven ("streeft ernaar") |
| PKIoverheid G4 [12] | Vóór november 2028 | Gebruikers van certificaten onder G1 Private en G3 | Vast: die certificaten vervallen dan. Gaat niet over PQC |
| Digikoppeling [4] en NCSC [5] | Geen PQC-termijn | Deelnemers aan Digikoppeling | Wel verplicht: TLS volgens het NCSC |

Voor gemeenten, RINIS en softwareleveranciers vonden we geen PQC-termijn die hen rechtstreeks bindt. De strategie noemt niet per organisatie wie eronder valt. De strategie wijst ook op artikel 13 van de Cyberbeveiligingswet, dat om beleid voor cryptografie vraagt. Voor wie van de DDAS-partijen die wet geldt, hebben we niet uitgezocht.

## 4. Wat de open pull requests al oplossen

Voordat een handtekening later te vervangen is, moet vaststaan hoe zij nu werkt. We legden `main` naast de open pull requests. De bevindingen gelden voor beide koppelvlakken, tenzij anders vermeld.

| Nr. | Bevinding op `main` | Wat de pull requests doen | Wat overblijft |
| --- | --- | --- | --- |
| **S1** | De YAML zegt "alleen digest getekend" (r. 9). `signing-encryptie` r. 13 zegt: over de bytes van de body. Dat zijn technisch verschillende handtekeningen. | **Opgelost voor de nieuwe versie** in PR 30 en PR 6: de handtekening gaat over de `Digest`. PR 29 en PR 5 melden dat de huidige versie bewust eenvoudiger is dan de standaard, maar lossen de tegenspraak niet op. | Zeg in de huidige versie duidelijk welke van de twee geldt, en pas de andere tekst aan. Zie [planning](#planning-eind-2027-als-streefdatum-niet-als-begin). |
| **S2** | De YAML noemt OAuth 2.0 met een eigen token-URL (r. 6 en 24-35). `iam` beschrijft toegang via FSC-contracten. | Niet geraakt. | Zie [voorstel E](#voorstel-e-yaml-bestanden). |
| **S3** | De specificatie verwijst naar FSC Core 1.0.0. | PR 30 en PR 6 maken er in de YAML 1.1.2 van. `uitgangspunten` en `berichten` blijven op 1.0.0. | Digikoppeling REST-API 4.0.1 verwijst naar FSC Core 2.0.0 [16]. Stem de versie af op het Digikoppeling-profiel en de FSC-groep, en noem die overal. Voor PQC maakt het niet uit: versie 1 en 2 kennen alleen klassieke algoritmes. |
| **S4** | `sigD`, `b64` en `crit` ontbreken in het voorbeeld van de handtekening. | **Grotendeels opgelost** in PR 30 en PR 6. | Het tijdstip van ondertekenen ontbreekt nog. Zie [voorstel D](#voorstel-d-aanvullingen-op-de-nieuwe-ondertekening). |
| **S5** | Het verzoek van CBS moet ook ondertekend zijn, maar de YAML definieert de headers alleen bij antwoord 200. | **Opgelost voor het verzoek** in PR 30 en PR 6. | De nieuwe tekst zegt dat alle antwoorden met inhoud de headers hebben. Foutmeldingen hebben ook inhoud, maar in de YAML geen handtekening. Leg per soort antwoord vast wie het maakt en of het ondertekend wordt: gegevens, fouten van de API, en fouten van FSC zelf (die komen van de inway of outway). |
| **S6** | Er zijn twee signingmodules met verschillende headernamen. Geonovum: `nlgov-adr-payload-sig`. Logius 1.0.0: `Payload-Signature` [10]. | PR 30 en PR 6 houden de naam van Geonovum aan. Dat past bij Digikoppeling REST-API 4.0.1, dat naar die module verwijst. | Welke module gaat gelden, is een open vraag voor Logius. Beantwoord die vóór invoering. Anders volgt er later misschien een tweede brekende wijziging. |
| **S7** | `transport` r. 35 staat zelfondertekende certificaten toe bij de acceptatiegroep. De groepsbeschrijving noemt PKIoverheid [8]. | **Opgelost** in PR 29, PR 5 en PR 6. | PR 30 bevat deze wijziging niet. Voor schuldhulpverlening is dus PR 29 nodig. |
| **S8** | Een eerdere tekst noemde een versleutelde payload. | Al hersteld op `main`. | Niets. |
| **S9** | `signing-encryptie` r. 9 noemt "Digital Signature" een EKU. Het is een KeyUsage, een ander veld in het certificaat. | Niet geraakt; de tekst staat ook in PR 30 en PR 6. | Verbeter de term en laat de juiste certificaatsoort bevestigen. |

PR 28 wijzigt de naam van een veld in het verzoek, niet de manier van ondertekenen. PR 33 verandert hoe de documentatie wordt gecontroleerd, niet de cryptografie. Wel stopt PR 33 de automatische voorvertoning van pull requests op de openbare website.

## 5. Voorstel in stappen

### Stap 1: nu in de specificatie

Onderstaande teksten zijn voorstellen. Ze blijven binnen Digikoppeling, FSC en de signingmodule. De voorstellen A, B, C en F staan los van de open pull requests. D en E vullen die aan. Wijzigingen horen in beide repository's.

#### Voorstel A: hybride sleuteluitwisseling

Voor `transport.md`, nieuwe paragraaf "Eisen aan TLS":

> De TLS-verbindingen tussen outway, inway, managers en directory voldoen aan Digikoppeling Beveiligingsstandaarden en de nieuwste TLS-richtlijnen van het NCSC.
>
> - Outway en inway ondersteunen TLS 1.3 en kiezen dat altijd als de ander het ook kan. De serviceaanbieder ondersteunt daarnaast TLS 1.2 waar Digikoppeling dat verplicht.
> - Outway en inway gebruiken bij TLS 1.3 hybride sleuteluitwisseling met `X25519MLKEM768`. `SecP256r1MLKEM768` en `SecP384r1MLKEM1024` (RFC 10024) mogen als beide partijen dat afspreken.
> - Gebruik van TLS 1.2 of van klassieke sleuteluitwisseling (ECDHE) vraagt een vooraf goedgekeurde uitzondering per verbinding, met een reden, een eigenaar en een einddatum. Ook dan gelden alleen instellingen die bij het NCSC "voldoende" of "goed" zijn.
> - Een client mag na een mislukte verbinding niet zelf opnieuw verbinden met zwakkere instellingen.
> - Voor verbindingen met de managers en de directory gelden dezelfde regels, zodra de groepsregels dat toelaten.
> - Partijen leggen per verbinding vast welke TLS-versie en welke sleuteluitwisseling is gebruikt, zonder persoonsgegevens. Zij doen dit op elk punt waar TLS eindigt en melden afwijkingen.
> - Netwerkonderdelen tussen outway en inway kunnen een groter eerste TLS-bericht (ClientHello) verwerken.

Waarom deze keuzes:

- **TLS 1.3 als eis.** Digikoppeling beveelt TLS 1.3 alleen aan, dus dit is een strengere keuze. Zij botst niet met de plicht voor TLS 1.2. De broncode van OpenFSC vraagt tussen outway en inway standaard al TLS 1.3. Andere producten zijn niet onderzocht.
- **Hybride als norm, met een tijdelijke uitzondering.** Over `X25519MLKEM768` schreef het NCSC eerst "overweeg", nu "configureer". Een verplichting zonder uitzondering gaat nog te ver: klassiek blijft "voldoende", en eerst moet bekend zijn wat alle partijen ondersteunen.

De tekst kan nu al als aangekondigde eis in de specificatie. Laat haar voor productie pas ingaan als een pilot geslaagd is en vaststaat dat de groepsregels het toelaten. Wie uitzonderingen goedkeurt, moet dan ook vaststaan. Voor de pilot is hybride wél een harde eis op de aangewezen route. Streef voor alle routes met een hoog risico naar een verplichting zonder uitzondering uiterlijk eind 2030, en liever eerder. Dat kan ook als de aanbieder TLS 1.2 voor andere routes blijft aanbieden.

#### Voorstel B: ook de interne trajecten

Voor `transport.md`:

> TLS tussen outway en inway beschermt niet het traject tussen de client en de outway, en niet het traject tussen de inway en de API. Elke partij is verantwoordelijk voor haar eigen traject.
>
> - Gaat een bericht daar over een netwerk, dan is dat versleuteld met TLS volgens de nieuwste richtlijnen van het NCSC. Is afluisteren daar een reëel risico, zeker op netwerken buiten eigen beheer, dan geldt ook de norm voor hybride sleuteluitwisseling.
> - Beheert een partij beide kanten van het traject, dan gebruikt zij bij voorkeur alleen TLS 1.3 met `X25519MLKEM768`.
> - Beëindigt een gateway, loadbalancer of firewall de TLS-verbinding, dan legt de partij vast waar dat gebeurt, hoe de andere kant wordt herkend, wie bij de leesbare gegevens kan en hoe het verkeer daarna beveiligd is.

De voorkeur voor alleen TLS 1.3 is een keuze van DDAS en sluit aan op het NCSC-profiel voor interne webservers (par. 5.2). De plicht van Digikoppeling voor TLS 1.2 gaat over de koppeling tussen partijen, niet over deze interne trajecten.

Het NCSC noemt een TLS-proxy ook als hulpmiddel: die kan een quantumveilige verbinding over een openbaar netwerk opzetten als de toepassing dat zelf niet kan (par. 1.9.3). Achter de inway is dat bruikbaar. Tussen outway en inway **niet zomaar**: FSC koppelt het toegangstoken aan het certificaat van de verbinding. Een proxy die het verkeer ongeopend doorgeeft, laat die controle in stand, maar maakt de verbinding ook niet quantumveilig. Een proxy die de verbinding opent, moet aantoonbaar zelf voldoen aan de FSC-eisen voor identiteit, groepscertificaat en tokenkoppeling. Zo'n proxy ziet bovendien alle gegevens leesbaar.

#### Voorstel C: onderbouwing van "geen berichtversleuteling"

Voor `uitgangspunten.md`, ter vervanging van de onderbouwing bij "Berichten worden niet versleuteld":

> - Berichten worden niet apart versleuteld. De vertrouwelijkheid hangt daardoor volledig af van TLS op elk traject.
> - Een aanvaller kan TLS-verkeer nu opslaan en later met een quantumcomputer ontsleutelen. Daarom is hybride sleuteluitwisseling de norm voor DDAS.
> - Extra versleuteling volgens de ADR-module lost dit nu niet op, omdat de sleutel van het bericht dan met RSA-OAEP is beschermd, en dat is ook kwetsbaar voor quantumcomputers.
> - DDAS heroverweegt deze keuze als een quantumveilige methode beschikbaar is in de ADR-module, of als berichten via een tussenpartij gaan lopen.

#### Voorstel D: aanvullingen op de nieuwe ondertekening

PR 30 en PR 6 hebben dezelfde tekst in `signing-encryptie` en dezelfde opbouw in de YAML. De kern klopt met de signingmodule: `PS256`, een losse handtekening, `sigD` met alleen `digest`, en een eigen berekening van de digest door de ontvanger. We stellen deze aanvullingen voor, op volgorde van belang.

**1. Voeg het tijdstip van ondertekenen toe.** JAdES verplicht dit in het eenvoudigste profiel (B-B). Zonder dat veld voldoet de handtekening niet aan dat profiel. Het is het tijdstip dat de ondertekenaar zelf opgeeft. De vorm hangt af van de versie [11]:

| JAdES-versie | Veld | `crit` |
| --- | --- | --- |
| v1.1.1, waar de signingmodule naar verwijst | `"sigT": "2026-12-17T08:00:00Z"` | `["sigD", "b64", "sigT"]` |
| v1.2.1, de nieuwste | `"iat": 1797494400` | `["sigD", "b64"]`, zoals nu in de pull requests |

Versie 1.2.1 staat `sigT` sinds 15 juli 2025 niet meer toe in nieuwe handtekeningen. Bij invoering in 2027 ligt `iat` daarom voor de hand, en dan hoeft `crit` niet te wijzigen. De signingmodule verwijst nog naar v1.1.1. Leg module, headernaam (S6) en JAdES-versie daarom samen vast, na navraag bij Logius. De volgorde van de namen in `crit` maakt niet uit.

**2. Leg de ondertekende tekst exact vast.** Kleine verschillen geven hier al een foute handtekening:

> - De digest wordt berekend over de bytes van de body zoals verzonden, vóór de ontvanger de JSON inleest. `Content-Encoding` (compressie) wordt bij deze berichten niet gebruikt.
> - De ondertekende inhoud is de regel `digest: SHA-256=<waarde>`: de headernaam in kleine letters, een dubbele punt, één spatie en de waarde, zonder spatie of regeleinde erachter.
> - De handtekening wordt berekend over de gecodeerde beschermde header, een punt en die regel. De ontvanger gebruikt daarvoor de header precies zoals ontvangen.

Het verbod op compressie is een nieuwe keuze. Toets bij CBS en de leveranciers of dat kan.

**3. Vul de controles van de ontvanger aan.** De pull requests beschrijven al de digest, het profiel, de certificaatketen, de intrekking en de handtekening. Voeg toe:

> - Mislukt een controle, dan weigert de ontvanger het bericht voordat de inhoud wordt verwerkt.
> - `Digest` en de handtekeningheader komen elk precies één keer voor. `Digest` bevat geldige base64 van precies 32 bytes.
> - `crit` bevat alle vereiste namen en geen onbekende. Geen veld in de beschermde header komt dubbel voor.
> - Het tijdstip is aanwezig en valt binnen een afgesproken marge.
> - Het certificaat is bedoeld voor ondertekenen en hoort bij de afzender die voor deze gegevensstroom wordt verwacht.

De laatste controle is belangrijk: een geldig PKIoverheid-certificaat van een andere organisatie mag niet genoeg zijn.

**4. Spreek drie dingen af** die nu open zijn:

- wat de ontvanger doet, en welke fout hij teruggeeft, als een handtekening ontbreekt of niet klopt, of als de intrekkingsstatus niet op te vragen is;
- hoe verzoek en antwoord aan elkaar worden gekoppeld, en hoe een opnieuw verstuurd oud bericht wordt herkend. Een marge op het tijdstip is daarvoor niet genoeg. De handtekening dekt alleen de body, niet het adres, de methode of de status;
- of handtekeningen later als bewijs moeten dienen. Het tijdstip is een verklaring van de ondertekenaar zelf, geen onafhankelijk bewijs.

**5. Publiceer een volledig controleerbaar voorbeeld:** body, `Digest`, beschermde header en complete handtekening, met testcertificaten. Het huidige voorbeeld in de YAML bevat bewust invulwaarden en is dus niet na te rekenen. Dit voorstel is nog niet getest met een JAdES-bibliotheek.

**6. Herstel de opmaak.** In `signing-encryptie` van beide pull requests staat tekst direct achter het einde van een codeblok (`` ```De velden ``). Daardoor verschijnt de rest van de uitleg, met alle controlestappen, op de website als code. Een regeleinde op die plek lost het op. Controleer dit in de gebouwde pagina.

**7. Voeg een paragraaf "Wisselbaarheid" toe,** zodat een volgend algoritme geen nieuwe verbouwing vraagt:

> - Toegestane algoritmes, sleutels en vertrouwde rootcertificaten zijn instellingen, geen vaste onderdelen van de programmacode.
> - Tijdens een overgang kan een ontvanger meer dan één toegestaan algoritme of rootcertificaat accepteren, met een afgesproken einddatum.
> - Wordt later een hybride handtekening ingevoerd, dan moeten beide delen kloppen.
> - Een nieuw algoritme wordt pas gebruikt als de signingmodule en PKIoverheid het toestaan, en na een nieuwe versie van deze specificatie.

#### Planning: eind 2027 als streefdatum, niet als begin

De pull requests stellen voor de nieuwe ondertekening pas eind 2027 door te voeren, na overleg met alle partijen. **Advies: streef ernaar dat eind 2027 iedereen over is, en stel de tekst eerder vast.** Bevestig de einddatum pas als de testen zijn geslaagd en er per aansluiting een overstapdatum is.

Waarom eind 2027 verdedigbaar is:

- Het is een brekende wijziging. CBS en alle leveranciers moeten verzenden én controleren aanpassen.
- Quantumcomputers maken het niet dringender. Het nieuwe profiel gebruikt net als het oude een klassiek algoritme, en vermindert het risico van later ontsleutelen niet.
- Er staan nog vragen open over de moduleversie en het tijdstip (S6 en voorstel D). Eén goede wijziging is beter dan twee.

Waarom wachten tot eind 2027 niet verstandig is:

- Tot die tijd spreken twee teksten in de huidige specificatie elkaar tegen (S1). Partijen kunnen daardoor iets verschillends bouwen.
- Wie in 2027 aansluit, bouwt anders eerst het oude en daarna het nieuwe.
- Vóór november 2028 vervallen ook de certificaten onder PKIoverheid G1 Private en G3 ([voorstel F](#voorstel-f-certificaten)). Plan die overstap ernaast, op basis van de vervaldatum per certificaat.

| Wanneer | Wat |
| --- | --- |
| Zo snel mogelijk | Navragen wat partijen hebben gebouwd. Daarna in de huidige versie (v1.0 en v1.2) verduidelijken welke handtekening geldt. Dat is alleen geen brekende wijziging als alle aansluitingen al dezelfde vorm gebruiken. |
| Eerste helft 2027 | De open vragen over de standaarden beantwoord, de pull requests aangevuld, en de nieuwe versie vastgesteld en gepubliceerd met ingangsdatum. Nieuwe aansluitingen bouwen deze versie zodra de andere kant die ook aankan. |
| Tweede helft 2027 | Testen met twee implementaties in beide richtingen (P8), en overstappen per verbinding. |
| Eind 2027 (streefdatum) | De oude ondertekening wordt niet meer geaccepteerd. |

Deze planning is een voorstel en vraagt instemming van de betrokken partijen.

**Zet de controle in de overgang liever niet uit.** Dat wordt in de pull requests als mogelijkheid genoemd. TLS en FSC blijven de verbinding dan wel beschermen, maar de ontvanger merkt een ontbrekende of foute handtekening niet meer op. Stap liever per verbinding en per richting over op een afgesproken datum, en leg vast welke vorm daar geldt. De ontvanger controleert tegen die afspraak, niet tegen wat het bericht zelf aangeeft. Gaat het mis, ga dan terug naar de vorige vorm, mét controle.

**Publiceer de nieuwe ondertekening als nieuwe versie in een eigen map.** PR 30 zet versie 2.0.0 in het bestand `v1.0/DDAS-SHV.yaml`. PR 6 doet hetzelfde in `v1.2/DDAS-VS.yaml`. De downloadlinks in de documentatie wijzen rechtstreeks naar `main`. Na het samenvoegen krijgt iedereen onder de oude versienaam dus meteen de nieuwe beschrijving. Dat geldt direct, ook zonder nieuwe publicatie van de website.

#### Voorstel E: YAML-bestanden

| Wat | Stand in PR 30 en PR 6 | Wat nog nodig is |
| --- | --- | --- |
| Headers bij het verzoek | Opgelost | Niets |
| Velden van de handtekening | Opgelost, behalve het tijdstip | Zie voorstel D, punt 1. `crit` bevat volgens de YAML "minimaal" twee namen; maak daar de exacte lijst van. |
| Patroon voor `Digest` | Ongewijzigd: `{43,44}` tekens, met `=` op elke plek | Maak het strikt: `^SHA-256=[A-Za-z0-9+/]{43}=$` |
| Beveiliging (r. 6 en 24-35) | Niet geraakt | Vervang de losse OAuth-token-URL en beschrijf per traject wat geldt. Tussen outway en inway: mTLS en `Fsc-Authorization`. De outway voegt het token toe, de inway controleert het. Bevestig eerst waar de OAuth-eis voor bedoeld is en of iemand de token-URL gebruikt. |
| FSC-versie (r. 11 en 67) | 1.1.2 | Zie S3 |
| Handtekening bij foutmeldingen | Niet geregeld | Zie S5 |
| Tweede YAML per repository | PR 30 verwijdert `v1.0/DDAS-VS.yaml`. PR 6 laat `v1.2/DDAS-SHV.yaml` staan met de oude ondertekening | Haal ook die weg, zodat er per gegevenssoort één bron is |
| Samenvoegen, schuldhulpverlening | PR 30 past op `main`, maar botst met PR 29 in `signing-encryptie` | Voeg eerst de splitsing (PR 29) samen en werk PR 30 daarop bij, in een eigen versiemap |
| Samenvoegen, vroegsignalering | PR 6 bevat ook de wijzigingen van PR 5. Beide botsen met `main`, dat sinds 27 augustus 2026 zelf een map `v1.2` heeft | Werk eerst PR 5 bij. Neem daarna alleen de ondertekening uit PR 6 over, op basis van het huidige v1.2-model. Anders kunnen latere wijzigingen in dat model verloren gaan |

#### Voorstel F: certificaten

> - RSA-certificaten voor TLS hebben een sleutel van minimaal 3072 bit. Het NCSC noemt 2048 tot 3071 bit "uit te faseren" en geeft de voorkeur aan ECDSA, bijvoorbeeld met P-256, als het certificaatprofiel en beide partijen dat toelaten.
> - Elke partij legt per certificaat de functie, de sleutel en de vervaldatum vast, en stapt vóór november 2028 over op PKIoverheid G4, of eerder als het certificaat verloopt. Partijen plannen dit samen met CBS en RINIS, met een periode waarin beide rootcertificaten worden vertrouwd.

Digikoppeling staat TLS-algoritmes met de score "uit te faseren" niet toe. Streng gelezen geldt dat ook voor RSA-sleutels korter dan 3072 bit. Controleer daarom ook bestaande certificaten. Voor ondertekening geldt deze TLS-regel niet rechtstreeks; daar is het certificaatprofiel van PKIoverheid bepalend.

Vraag nu geen certificaten met ML-DSA voor TLS. Het NCSC beveelt die nog niet algemeen aan, omdat de standaard voor TLS niet af is en de handtekeningen en sleutels veel groter zijn. Het NCSC adviseert wel om automatische uitgifte te gebruiken en servers te kiezen die meer dan één certificaat tegelijk aankunnen. Beide helpen later bij de overstap.

Let bij de overstap ook op FSC. Er zijn drie gevallen:

| Wat verandert | Wat moet opnieuw |
| --- | --- |
| Het certificaat waarmee een lopend contract is ondertekend, verloopt | Het contract opnieuw ondertekenen |
| De sleutel die in het contract is vastgelegd | Een nieuw contract |
| Het certificaat van de client, ook bij dezelfde sleutel | Nieuwe toegangstokens, want die horen bij het certificaat |

De overstap is zo een goede oefening voor quantumveilige certificaten.

### Stap 2: pilot in acceptatie

Doel: aantonen dat de verbinding tussen CBS en een leverancier hybride is, en zichtbaar maken wanneer dat niet zo is. Begin met CBS en één leverancier, met testgegevens. Deelname is vrijwillig en vraagt instemming van de partijen.

| Nr. | Test | Geslaagd als |
| --- | --- | --- |
| P1 | Inventaris per partij: FSC-product, versie en instellingen, groepsregels, waar TLS eindigt, interne trajecten, soort en lengte van de sleutels, gebouwde ondertekening | Elk punt is ingevuld. Elk "onbekend" heeft een eigenaar en een manier om het uit te zoeken |
| P2 | Hybride is verplicht op de testroute | Elk punt waar TLS eindigt meldt bij een volledige nieuwe verbinding TLS 1.3 en `X25519MLKEM768`, ook achter een proxy. Hervatten wordt apart getest, vanaf een verbinding die aantoonbaar hybride was: ook dan volgt een nieuwe hybride uitwisseling, of hervatten staat uit. Gegevens in het eerste bericht (0-RTT) staat uit |
| P3a | Eén kant kan alleen klassiek TLS 1.3, op een route met een goedgekeurde uitzondering | De verbinding lukt en de afwijking is zichtbaar in de meting |
| P3b | Beide kanten bieden TLS 1.2 en 1.3 aan, met de afgesproken hybride instelling | De verbinding kiest TLS 1.3 met `X25519MLKEM768` |
| P3c | De client kan alleen TLS 1.2 | Waar Digikoppeling TLS 1.2 verplicht, ondersteunt de aanbieder dat met toegestane instellingen. De verplichte hybride route weigert dezelfde client. Geweigerde pogingen en geslaagde afwijkingen worden apart geteld |
| P4 | Eén kant eist hybride, de ander kan het niet | De verbinding mislukt met een duidelijke melding, zonder nieuwe poging met zwakkere instellingen |
| P5 | Route met de echte firewalls, gateways en proxy's | De hybride verbinding en een verzoek met antwoord lukken binnen de afgesproken grenzen voor tijd en fouten, zonder stille terugval. Certificaatcompressie staat eerst uit; het NCSC adviseert die, maar noemt haar optioneel. Meet het effect apart |
| P6 | Grootste bericht (25.000 of 50.000 records) | Opbouwtijd, antwoordtijd en foutpercentage blijven binnen vooraf afgesproken grenzen |
| P7 | Grote headers in verzoek én antwoord, met testcertificaten in een losse testopstelling | Per onderdeel en HTTP-versie is de grens bekend, per header en voor alle headers samen. Vlak onder de grens komt de handtekening ongeschonden aan, vlak erboven volgt een duidelijke weigering |
| P8 | Ondertekening volgens PR 30 en PR 6 met de aanvullingen uit voorstel D, met twee implementaties in beide richtingen | Een goed bericht wordt geaccepteerd. Geweigerd worden: gewijzigde body of digest, onbekende of ontbrekende `crit`-naam, verkeerde `sigD`, ontbrekend tijdstip, dubbele headers, verkeerde afzender en ongeldige keten |
| P9 | De drie gevallen uit voorstel F, elk apart | Contracten en tokens werken daarna weer, en de stappen zijn vastgelegd |
| P10 | Terugdraaien | De oude instelling is binnen een afgesproken tijd terug |

P7 is belangrijk voor later. Quantumveilige handtekeningen en sleutels zijn veel groter. Een handtekening met ML-DSA-65 is 3.309 bytes en de publieke sleutel 1.952 bytes [11]; een RSA-handtekening met een sleutel van 3072 bit is 384 bytes. In elk certificaat van de keten zitten beide. Ter vergelijking: de webserver nginx accepteert standaard 8 kB per headerregel in een verzoek [17]. Dat is een voorbeeld, geen grens die in de keten is gemeten. Certificaatcompressie in TLS lost dit niet op: die verkleint alleen de certificaten van de verbinding zelf. De keuze om de hele keten in elke header mee te sturen, is dus een aandachtspunt bij quantumveilige certificaten. Meet dit met testcertificaten. Dit is een punt om bij Logius in te brengen. Gebruik ML-DSA alleen in deze losse opstelling: het voorgeschreven profiel staat het niet toe.

### Stap 3: wachten op de standaarden

| Wat | Waarop wachten we | Wat kan DDAS intussen |
| --- | --- | --- |
| Quantumveilige handtekening onder berichten | Een nieuw algoritme in de ADR-signingmodule | De nieuwe ondertekening invoeren, en het headerprobleem inbrengen bij Logius |
| Quantumveilige contracten en tokens | Nieuwe versie van FSC Core, daarna FSC-producten | Wens indienen bij Logius |
| Quantumveilige certificaten | De TLS-standaard voor ML-DSA (nog een concept), PKIoverheid, en daarna uitgifte door certificaatleveranciers | Overstap op G4, en een migratieplan voor certificaten en contracten |
| TLS 1.2 helemaal uitzetten | Digikoppeling en de groepsregels bij RINIS | Meten hoeveel verbindingen nog terugvallen |
| Quantumveilige berichtversleuteling | IETF, daarna de ADR-encryptiemodule | Niets bouwen |
| Bewijs op lange termijn | Een besluit, geen standaard: bewijsdoel en bewaartermijn | Dit besluit voorbereiden. Zo nodig tijdstempels, controlegegevens en een zwaarder JAdES-profiel onderzoeken |

Herzie deze analyse elk jaar, en eerder als het NCSC of Digikoppeling een nieuwe versie uitbrengt, of als FSC, de ADR-module of PKIoverheid quantumveilige algoritmes toelaat.

## Wat eerst besloten of afgestemd moet worden

1. **Ondertekening:** de definitieve tekst van PR 30 en PR 6, de moduleversie en headernaam, en de planning. Dit vraagt overleg met CBS en de leveranciers, en navraag bij Logius.
2. **Inventaris en pilot:** of partijen willen meedoen aan P1, en daarna aan een afgebakende pilot.
3. **Risico en bewijs:** de verwerkingsverantwoordelijken stellen per gegevensstroom het risico vast, en bepalen of en hoe lang handtekeningen als bewijs nodig zijn.
4. **Streefdatum:** eind 2030 als uiterste datum waarop hybride sleuteluitwisseling aantoonbaar werkt op de routes met een hoog risico.

## Wat we niet konden vaststellen

- Wat CBS, RINIS en de leveranciers werkelijk gebruiken. Dit is een bureauonderzoek: we hebben geen systemen getest en nog geen partijen bevraagd.
- Of er tussen outway en inway onderdelen staan die TLS beëindigen of hybride verbindingen blokkeren.
- Welke ondertekening partijen nu hebben gebouwd: over de body of over de digest. Ook niet of er compressie wordt gebruikt.
- Welke TLS-regels in de RINIS-groep gelden.
- Welke NCSC-versie formeel geldt voor DDAS: de versie die Digikoppeling noemt, of de nieuwste waar de API Design Rules naar verwijzen.
- Hoe Logius de regel uitlegt dat G4-sleutels bij het NCSC "goed" moeten zijn, voor certificaatuitgevers die de nationale aanbeveling volgen. Die regel verwijst naar de nieuwste NCSC-versie. Daarin is geen klassieke sleutel beter dan "voldoende", en het NCSC schrijft zelf dat "goed" nu niet op alle onderdelen haalbaar is [5, 12].
- Of iemand de OAuth-token-URL uit de YAML gebruikt.
- De bewaartermijn van handtekeningen en FSC-loggegevens.
- Wanneer FSC, de ADR-module en PKIoverheid quantumveilige handtekeningen gaan ondersteunen. Geen van drie noemt een datum.

## Bronnen

Alle bronnen zijn geraadpleegd op 17 december 2026. Per bron is toen op de pagina van de uitgever gekeken of er een nieuwere versie was. Waar dat niet kon, staat dat erbij.

| Nr. | Bron | Versie en datum |
| --- | --- | --- |
| 1 | AIVD, CWI en TNO, [Het PQC-migratiehandboek](https://publications.tno.nl/publication/34643387/XTdELY16/TNO-2024-pqc-ne.pdf) | 2e editie, december 2024. Nieuwere editie gezocht, niet gevonden |
| 2 | Model-DPIA DDAS voor [schuldhulpverlening](https://www.divosa.nl/sites/default/files/2026-12/DDAS-Schuldhulpverlening-model-DPIA-V4.docx) en [vroegsignalering](https://www.divosa.nl/sites/default/files/2026-12/DDAS-Vroegsignalering-model-DPIA-V2-dec2026.docx), onderdelen persoonsgegevens en bewaartermijnen | V4, 9 december 2026; 2.0, 16 december 2026 |
| 3 | NIS Cooperation Group, [EU-routekaart voor PQC](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) en [vragen en antwoorden](https://ec.europa.eu/newsroom/dae/redirection/document/132120), vraag 2.1 en 4.1 | 1.1, 11 juni 2025; 15 april 2026. Een tweede deel is in de maak |
| 4 | Logius, [Digikoppeling Beveiligingsstandaarden en voorschriften](https://gitdocumentatie.logius.nl/publicatie/dk/beveilig/3.0.1/), TLS004, TLS006 en TLSCIPH001 | 3.0.1, 21 april 2026 |
| 5 | NCSC, [Beveiligingsrichtlijnen TLS](https://www.ncsc.nl/api/media/sites/default/files/TLS%20guidelines%202026-12%20NL%20v1.0.pdf), par. 1.9.3, 3.1 tot en met 3.5, 3.7.3, 4.4 en 5.2, via de [overzichtspagina](https://www.ncsc.nl/transport-layer-security/ict-beveiligingsrichtlijnen-voor-transport-layer-security) | 2026-12 v1.0, 9 december 2026. Ter vergelijking ook [2025-05](https://www.ncsc.nl/api/media/sites/default/files/TLS-Richtlijnen-2025-05.pdf), verouderd |
| 6 | IETF, [RFC 10024](https://www.rfc-editor.org/info/rfc10024) hybride sleuteluitwisseling voor TLS 1.3; NIST, [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM) | augustus 2026; 13 augustus 2024 |
| 7 | Logius, [FSC Core](https://gitdocumentatie.logius.nl/publicatie/fsc/core/2.0.0/) | 2.0.0, 21 april 2026 |
| 8 | [FSC-groepen](https://fsc-standaard.nl/groepen) | zonder versie |
| 9 | RINIS, [OpenFSC-broncode](https://gitlab.com/rinis-oss/fsc/open-fsc) | v2.10.1, commit `8d83b36`, 16 december 2026 |
| 10 | ADR-signingmodule van [Geonovum](https://geonovum.github.io/KP-APIs/API-strategie-modules/signing-jades/) en van [Logius](https://gitdocumentatie.logius.nl/publicatie/api/mod-signing/1.0.0/) | 6 september 2024; 1.0.0, 18 juni 2026 |
| 11 | ETSI, TS 119 182-1 (JAdES) [v1.1.1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.01.01_60/ts_11918201v010101p.pdf) en [v1.2.1](https://www.etsi.org/deliver/etsi_ts/119100_119199/11918201/01.02.01_60/ts_11918201v010201p.pdf) en [TS 119 312](https://www.etsi.org/deliver/etsi_ts/119300_119399/119312/02.01.01_60/ts_119312v020101p.pdf); IETF, [RFC 9964](https://www.rfc-editor.org/info/rfc9964) ML-DSA voor JOSE; NIST, [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (ML-DSA) en [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) (SLH-DSA) | JAdES v1.1.1, maart 2021, en v1.2.1, juli 2024; TS 119 312 v2.1.1, juni 2026; RFC mei 2026; FIPS 13 augustus 2024 |
| 12 | Logius, [PKIoverheid CP](https://cp.pkioverheid.nl/pkioverheid-por-v5.4.html) en [overstappen op G4](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid/overstappen-op-de-nieuwe-generatie-pkioverheid-certificaten-g4) | 5.4, 1 juli 2026; 2 september 2026 |
| 13 | Logius, [ADR-encryptiemodule](https://gitdocumentatie.logius.nl/publicatie/api/mod-encryption/1.0.0/); IETF-concept [PQC voor JOSE HPKE](https://datatracker.ietf.org/doc/draft-ietf-jose-hpke-pq-pqt/) | 1.0.0, 18 juni 2026; concept 02, 4 december 2026 |
| 14 | Go, [release notes 1.24](https://go.dev/doc/go1.24) en [GODEBUG](https://go.dev/doc/godebug) | februari 2025; doorlopend |
| 15 | [Rijksbrede Quantumstrategie](https://open.overheid.nl/overheid/openbaarmakingen/api/v0/attachment/e5ed8acc-e60c-49b0-bda9-fc32fd24b457), p. 36-37 | oktober 2026 |
| 16 | Logius, [Digikoppeling REST-API](https://gitdocumentatie.logius.nl/publicatie/dk/restapi/4.0.1/) | 4.0.1, 21 april 2026 |
| 17 | nginx, [large_client_header_buffers](https://nginx.org/en/docs/http/ngx_http_core_module.html#large_client_header_buffers) | zonder versie |
| 18 | Logius, [API Design Rules](https://gitdocumentatie.logius.nl/publicatie/api/adr/2.2.3/), par. 2.11 | 2.2.3, 8 december 2026 |
