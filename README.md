# Ostolaskujen Power BI -raporttipohja

Muokattava Power BI -projekti sisältää yhden yhteenvetosivun, ostojen kokonaissumman, aineiston rivimäärän ja erillisten toimittajanimien määrän sekä erittelyt kuukauden, toimittajan, toimialan ja palveluluokan mukaan. Toimialasuodatin vaikuttaa sivun visualisointeihin. Kaikki lähdeaineiston 14 kenttää ovat käytettävissä raportin jatkokehityksessä.

## Käyttöönotto

1. Asenna Windowsille ajantasainen Power BI Desktop. Ota tarvittaessa käyttöön Power BI Project (PBIP) ja Power BI Enhanced Report Format (PBIR) Power BI Desktopin esikatseluasetuksista.
2. Kopioi koko projektikansio Windows-koneelle. Avaa [Ostolaskut.pbip](Ostolaskut.pbip).
3. Valitse **Muunna tiedot → Muokkaa parametreja**. Aseta `TiedostonPolku` Excel-tiedoston täydelliseksi Windows-poluksi, esimerkiksi `C:\Ostolaskut\ostolaskutiedot-2025.xlsx`. `LahteenTyyppi` on oletuksena `Paikallinen`.
4. Hyväksy muutokset ja valitse **Päivitä**. Hyväksy tarvittaessa tietolähteen käyttöoikeudet. Projektiin ei ole tallennettu datavälimuistia, joten visualisoinnit täyttyvät vasta onnistuneen päivityksen jälkeen.
5. Tallenna projekti tai halutessasi erikseen PBIX-muotoon.

## Aineisto verkko-osoitteesta

Valitse parametrille `LahteenTyyppi` arvo `Verkko` ja aseta `VerkkoOsoite` osoittamaan **suoraan ladattavaan XLSX-tiedostoon**, ei esimerkiksi verkkosivuun tai jakolinkin esikatseluun. Päivitä tämän jälkeen tiedot ja määritä Power BI:n pyytämät käyttöoikeudet. Esimerkkiosoite ei ole toimiva tietolähde.

Verkkoaineistossa on oltava samat sarakeotsikot sekä välilehti `Ostolaskudata 2025`. Muuta tarvittaessa välilehden nimi Power Queryn `Ostolaskut`-kyselyssä. Power BI Service -päivitys voi edellyttää erikseen määritettyjä käyttöoikeuksia tai tietoyhdyskäytävää; verkko-osoitteen ja tiedoston on oltava palvelun saavutettavissa. Älä tallenna salasanoja tai salaisia tunnuksia parametreihin.

## Tulkinta ja rajaukset

- Ostot ovat `Summa`-kentän nettosumma, myös mahdolliset negatiiviset rivit huomioiden. Arvonlisäverokäsittelyä ei ole päätelty aineistosta.
- Aineiston rivit eivät välttämättä vastaa yksittäisten laskujen määrää. Toimittajamittari laskee `Reskontranro(T)`-kentän eri nimet, ei yksilöllisiä Y-tunnuksia.
- Kuukausi perustuu tapahtumapäivään. Vuoden 2025 tiedostossa on myös muiden vuosien päivämääriä; niitä ei ole rajattu pois.
- Alkuperäinen tiedosto sisältää 49 080 tietoriviä ja rivien summa on 97 630 146,11. Näitä lukuja voi käyttää ensimmäisen päivityksen tarkistukseen, jos suodattimia ei ole valittu.
