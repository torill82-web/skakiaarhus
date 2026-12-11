# Etaper og acceptkriterier
1. Projektstruktur, migrations, RLS, kilderegister. Lokal opsætning dokumenteret; 19 kilder, 18 aktive.
2. Offentlig UI med mærkede fixtures. Mobil/desktop; kombinerede filtre, kalender, faste tilbud og detaljer fungerer. Ingen falske live-events.
3. Undersøg og implementer Aarhus Grand Prix, Nordre og DSU. Dokumenter adgang, format, pagination, års-/sæsonskift og lokale spillesteder. Fixtures og gentagen kørsel uden dubletter.
4. Fortolkning, validering, dedup og review. Test modstridende dato, ukendt adgang, ferie og prompt injection. Ingen kritisk usikkerhed autopubliceres.
5. Admin og redaktion. Login/RLS, manuel oprettelse, noter på tre scopes, overrides, regler, preview, historik. Test at scraper ikke overskriver tekst og at private noter ikke lækkes.
6. Resterende 15 aktive kilder. Hver adapter har test og dokumenteret status; blokeringer synlige. Ingen Facebook.
7. CI daglig kørsel, mail ved nye spørgsmål og vedvarende fejl. Test idempotens, isolerede fejl, retry og mail-dedup. Kræver credentials.
8. QA og lancering efter ejers godkendelse: verificer faktiske events mod kilder, mobil, adgang, tidszoner, sikkerhed, backup og driftsbudget. Ingen fixtures i produktion.
9. Eventuel Facebook-integration efter særskilt vurdering.
