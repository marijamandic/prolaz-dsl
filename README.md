# Predlog projekta: DSL za semafore na raskrsnici

Predlog - tekstualni jezik za opis raskrsnice i rada njenih semafora. Alat proverava da li je opisani plan bezbedan, a zatim od njega generiše vremenski dijagram, animaciju i izveštaj simulacije.

**Tim:** Ana Poparić, Marija Mandić

## Motivacija

Plan rada semafora mora da poštuje više pravila odjednom: sukobljeni smerovi ne smeju zajedno da imaju zeleno, pešaci moraju da stignu da pređu ulicu, a čekanje ne sme da bude predugo. Takve greške se teško uočavaju u tabeli sa vremenima ili u kodu opšte namene.

Naš jezik koristi pojmove iz samog domena (smer, prelaz, sukob, faza), pa plan može da napiše i pročita i neko ko nije programer. Projekat je edukativna simulacija i nije namenjen upravljanju pravim semaforima.

## Primer jezika

Korisnik opisuje raskrsnicu u fajlu sa ekstenzijom `.semafor`. Sintaksa je predlog i može da se menja tokom izrade.

```
intersection "Centar" {
  signal sever_jug    traffic 12 per min
  signal istok_zapad  traffic 8 per min

  crossing pesaci_istok  length 12 m
  crossing pesaci_sever  length 12 m

  conflict sever_jug with istok_zapad, pesaci_sever
  conflict istok_zapad with pesaci_istok

  phase A 30s: green sever_jug, pesaci_istok
  phase B 25s: green istok_zapad, pesaci_sever

  yellow 3s
  all red 2s
  max red 45s
}
```

- **signal:** smer kretanja vozila i očekivani broj vozila u minuti.
- **crossing:** pešački prelaz i njegova dužina.
- **conflict:** smerovi i prelazi koji ne smeju istovremeno da imaju zeleno.
- **phase:** period u kom navedeni smerovi i prelazi imaju zeleno.
- **yellow, all red:** trajanje žutog i pauze u kojoj svi imaju crveno, posle svake faze.
- **max red:** najduže dozvoljeno trajanje crvenog.

Faze se ponavljaju ukrug. Ciklus u primeru traje 65 s: 30 s i 25 s zelenog i dva prelaza od po 5 s.

## Semantičke provere

Posle provere sintakse alat proverava smisao plana i za svaki problem prikazuje poruku sa mestom u fajlu:

1. Sukobljeni smerovi i prelazi nemaju zeleno u istoj fazi.
2. Svaki smer i prelaz dobija zeleno bar u jednoj fazi.
3. Zeleno za pešake traje dovoljno za dužinu prelaza.
4. Crveno ni za koga ne traje duže od `max red`.
5. Zeleno je dovoljno dugo za očekivani broj vozila (upozorenje).

Na primer, ako se `pesaci_istok` doda u fazu B, alat prijavljuje:

```
Faza B: pesaci_istok i istok_zapad su u sukobu, a imaju zeleno istovremeno.
```

## Šta se generiše

Od ispravnog opisa nastaje HTML stranica koja radi bez servera i sadrži:

- **Vremenski dijagram:** boje svetla za svaki smer i prelaz tokom jednog ciklusa.
- **Animaciju:** raskrsnicu odozgo, sa semaforima, vozilima i pešacima.
- **Izveštaj simulacije:** prosečno čekanje i najduži red vozila po smeru, za poređenje različitih planova.

Predviđene komande su:

```bash
textx check centar.semafor
textx generate centar.semafor --target html
```

## Tehnologije i organizacija

- **Jezik i provere:** Python i textX.
- **Generator:** Jinja2 šabloni, HTML, SVG i JavaScript.
- **Podrška za editor:** ekstenzija za VS Code sa bojenjem sintakse, dopunom koda i prikazom grešaka.
- **Testovi:** pytest, sa ispravnim i neispravnim primerima raskrsnica.
- **Instalacija:** paket sa `pyproject.toml`, preko `pip`-a direktno iz repozitorijuma.
- **Organizacija:** javni GitHub repozitorijum, zadaci kao issue-i, Kanban tabla i MIT licenca.

## Obim i podela posla

Osnovna verzija podržava jednu raskrsnicu sa četiri kraka i fazama fiksnog trajanja.

| Oblast | Članica 1 | Članica 2 |
| --- | --- | --- |
| Gramatika | Smerovi, prelazi i sukobi | Faze, trajanja i saobraćaj |
| Semantičke provere | 1 i 2 | 3, 4 i 5 |
| Generisani sadržaj | Animacija | Simulacija, vremenski dijagram i izveštaj |
| Podrška za VS Code | Bojenje sintakse | Dopuna koda i prikaz grešaka |

Testove, primere, pakovanje i dokumentaciju radimo zajedno.
