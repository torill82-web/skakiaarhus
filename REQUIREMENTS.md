# Krav til MVP
## Offentlig side
- Ingen login. Mobilvenlig kronologisk liste over de næste 30 dage samt månedskalender og separat oversigt over faste ugentlige tilbud.
- Søg på titel, arrangør og sted. Kombiner filtre for område, alder, adgang, aktivitetstype og niveau; vis aktive filtre og nulstil.
- Skeln mellem formel aldersadgang og anbefalet målgruppe; børn, unge, voksne, alle, ukendt. Gem eventuelle præcise aldersgrænser.
- Adgang: åben uden medlemskab, bestemt klubmedlemskab, medlemskab af vilkårlig klub, prøvetime mulig, ukendt. Tilmelding er et separat felt.
- Typer: social skak, klubskak, undervisning, turnering, simultan, andet. Niveau: begynder, øvet, alle, ukendt.
- Detaljer: dato, tid, adresse, arrangør, pris, tilmelding, adgang, niveau, kilde-links, senest verificeret, aflysning og redaktionel tekst under Godt at vide.
- Ukendte oplysninger må ikke gættes. Ukendt adgang må ikke fremstå som åben. Aflyste events markeres tydeligt.
- Arrangøroversigt med faste tilbud. Geografi omfatter også Hadsten, Hornslet, Hørning og øvrigt relevant opland; national kalender filtreres på fysisk spillested.
## Redaktion
- Beskyttet admin med dashboard, godkendelseskø, events, arrangører, kilder, regler, fejllog og historik.
- Opret events manuelt; rediger alle felter; forhåndsvis og publicer. Tilføj offentlige tips, links og private noter på forekomst-, aktivitets- eller arrangørniveau. Arrangørnoter vises kun hvor redaktøren har valgt relevans. Mulighed for Redaktionens anbefaling (foreslået, valgfri).
- Redaktionelle felter og overrides gemmes separat; scraping må aldrig overskrive dem. Konflikt med ny kilde skaber spørgsmål.
- Spørg kun om konkrete usikre felter: dato, adgang, målgruppe, relevans, dublet, ferie eller konflikt. Vis original kildeuddrag og foreslåede svar. Tillad rettelse, godkendelse, afvisning og udsættelse.
- Gem genbrugelige regler efter eksplicit valg af scope; nye modstridende oplysninger genåbner vurderingen. Undgå gentagne spørgsmål om samme uændrede problem.
- Daglig mail kun ved åbne nye spørgsmål eller vedvarende kildefejl; link til admin, ingen følsomme oplysninger i mail. Manuel genkørsel.
## Indsamling
- 18 aktive kilder, Facebook deaktiveret. Daglig kørsel; hver kilde isoleres. Registrer nye, ændrede og aflyste events. Manglende opslag eller fejl er ikke en aflysning.
- Foretræk API/feeds, derefter HTML; browser kun ved behov og tilladelse. Respekter vilkår, robots og rate limits. Ingen omgåelse af login.
- Sammenlæg dubletter med kildeproveniens; behold konflikter. Brug stabilt kilde-ID og normaliseret titel/sted/dato som kandidatsignal, ikke som eneste bevis.
- LLM kun til struktureret fortolkning af ustruktureret tekst. Kræv belæg pr. felt, valider schema og datoer deterministisk. Behandl kildetekst som ubetroet data, aldrig instruktioner.
- Publicer entydige events automatisk; bloker nye events ved usikkerhed om kritiske felter. Pris kan være ukendt. Behold sidste godkendte version ved konflikt med ny indsamling, med tydelig status hvis relevant.
- Gentagelser med gyldighedsperiode og undtagelser; antag ikke ferieaflysninger. Ukendt ferieafholdelse sendes til vurdering. Vis kun forekomster inden for bekræftet periode.
