# Prolaz - predlog projekta

- Predmet: Jezici specifični za domen
- Tim: Ana Poparić (R2 37/20226), Marija Mandić (R2 48/2026)

## Uvod i motivacija

Prvenstvo prolaza na raskrsnici je obavezan deo obuke u auto-školi. Učenici ga često vežbaju na papiru: slika prikazuje raskrsnicu sa numerisanim vozilima, a zadatak je napisati redosled kojim vozila prolaze. Redosled zavisi od više pravila koja važe istovremeno: znakova, pravila desne strane, levog skretanja, vozila na šinama i vozila sa uključenim plavim svetlom.

Na času predavač objašnjava zašto je neki odgovor tačan. Kod kuće tog objašnjenja nema: sa papira se ne vidi koje je pravilo prekršeno, a ni da li zadatak ima više ispravnih redosleda. Pravljenje novih zadataka je takođe sporo, jer za svaku situaciju treba nacrtati sliku, odrediti rešenje i napisati objašnjenje. Kada se u situaciji promeni jedan znak, sve troje mora ponovo da se uradi i lako prestane da se slaže.

Predlažemo jezik specifičan za domen u kome se deklarativno opisuju i saobraćajne situacije i pravila prvenstva prolaza. Slika, tačan redosled, objašnjenje i interaktivna vežba nastaju automatski iz tog opisa.

## Šta Prolaz radi

Prolaz se sastoji od dva povezana jezika: jednog za situacije i jednog za pravila. U fajlu sa ekstenzijom `.prolaz` autor zadatka opisuje:

- oblik raskrsnice (četiri kraka ili T-raskrsnica) i put sa prvenstvom prolaza, koji može i da skreće;
- znakove na ostalim prilazima (`ustupi`, `stop`);
- vozila na svakom prilazu, redom kojim stoje u koloni, sa brojem, vrstom i smerom kretanja;
- da li vozilo ima uključeno plavo svetlo;
- opciono, redosled koji autor očekuje.

Autor **ne upisuje rešenje**. Alat ga računa iz pravila saobraćaja, koja se zadaju u posebnom fajlu sa ekstenzijom `.pravila`. Svako pravilo ima naziv, član i stav zakona na koji se oslanja (ako postoji), uslov (`kada`) i posledicu (`onda`), odnosno ko koga propušta. Tako predavač može da pročita i proveri pravila bez poznavanja programiranja.

**Autor** je osoba koja na našem jeziku piše zadatke, na primer predavač u auto-školi. Početnu zbirku zadataka napisaćemo mi. **Učenik** ne piše kod, već rešava gotovu vežbu u pregledaču.

Na osnovu opisa, alat treba da:

1. **proveri opis** i prijavi greške (videti [Semantičke provere](#semantičke-provere));
2. **izračuna sve ispravne redoslede** i razlog za svako ustupanje prolaza, a prijavi i situaciju u kojoj pravila ne određuju ko prolazi prvi;
3. **generiše** interaktivnu HTML vežbu i radni list za štampu, sa rešenjima na posebnoj strani;
4. **pravi nove nasumične situacije** koje imaju tačno jedan ispravan redosled, pa učenik uvek ima šta da vežba;
5. **pruži podršku za editor** VS Code: bojenje sintakse, dopunu koda i prikaz grešaka iz tačke 1 direktno u editoru.

Jezik planiramo da implementiramo pomoću biblioteke **textX**, a projekat da spakujemo kao Python paket koji se instalira alatom `pip` i ima komandu `prolaz`. Jezici i generatori biće registrovani u `pyproject.toml`, pa će moći da se koriste i preko komande `textx`:

```sh
textx check primer.prolaz
textx generate primer.prolaz --target vezba
textx generate primer.prolaz --target radni-list
```

### Kako nastaje rešenje

Provere, računanje redosleda i generatori rade nad istim modelom, pa slika, rešenje i objašnjenje ne mogu da se raziđu:

```text
situacije (.prolaz)  --(textX)--\                              /--> interaktivna vežba (HTML)
                                 >--> provere --> redosled -->
pravila   (.pravila) --(textX)--/                              \--> radni list i rešenja
```

Za svaka dva vozila čije se putanje ukrštaju alat određuje ko kome ustupa prolaz i po kom pravilu:

1. Pravila se proveravaju redom kojim su napisana, od najjačeg ka najslabijem.
2. Pravilo ne zna unapred koje vozilo treba da propusti drugo, pa se proverava dva puta: jednom je prvo vozilo `A`, a drugo `B`, a zatim obrnuto.
3. Čim se nađe pravilo čiji je uslov ispunjen, ono odlučuje, a ostala se ne gledaju.

Na primer, auto i tramvaj dolaze na raskrsnicu bez znakova, a auto dolazi tramvaju sa desne strane. Pravilo „Tramvaj“ je napisano pre pravila „Desna strana“, pa ono odlučuje i auto propušta tramvaj.

Dva vozila koja iz suprotnih smerova skreću levo prolaze jedno pored drugog, pa se njihove putanje ne smatraju ukrštenim.

Ispravni su svi redosledi koji poštuju sva dobijena ustupanja i redosled vozila u koloni. Broj ispravnih redosleda može biti:

- **jedan:** pravila potpuno određuju rešenje;
- **više:** neka vozila mogu da prođu bilo kojim redom, pa vežba prihvata svaki ispravan odgovor;
- **nijedan:** vozila čekaju jedno drugo u krug.

Primer za poslednji slučaj je raskrsnica bez znakova na koju istovremeno stignu četiri vozila, po jedno sa svake strane, i sva idu pravo. Pravilo desne strane i tada važi, ali svako vozilo ima drugo vozilo sa svoje desne strane, pa svako nekoga čeka. Vozači tada moraju da se dogovore, i alat to posebno prijavljuje.

## Primer

Sledeći primer pokazuje kako zamišljamo zbirku sa dve situacije. U prvoj glavni put skreće, a policijsko vozilo nema uključeno plavo svetlo, pa za njega važe ista pravila kao za ostala vozila. U drugoj nema znakova, a jedno vozilo je tramvaj.

```text
zbirka "Prvenstvo prolaza" {

    situacija "Policija bez plavog svetla" {
        glavni_put jug - istok        // glavni put skreće
        ustupi sever
        ustupi zapad

        sa zapad: 1 policija pravo    // plavo svetlo nije uključeno
        sa istok: 2 automobil pravo, 5 automobil pravo   // kolona
        sa sever: 3 automobil pravo
        sa jug:   4 automobil pravo

        ocekuj redosled 2, 5, 4, 1, 3
    }

    situacija "Tramvaj na raskrsnici bez znakova" {
        sa istok: 1 automobil pravo
        sa jug:   2 tramvaj pravo
        sa zapad: 3 automobil levo
    }
}
```

Uključeno plavo svetlo navodi se posle smera kretanja:

```text
sa zapad: 1 policija pravo plavo_svetlo
```

Pravila na koja se situacije oslanjaju zamišljamo ovako. `A` i `B` su dva vozila čije se putanje ukrštaju:

```text
propis "Srbija" {
    pravilo "Plavo svetlo" clan 108 stav 7 {
        kada B ima_plavo_svetlo i A ne ima_plavo_svetlo
        onda A_propusta_B
    }
    pravilo "Put sa prvenstvom" {               // sledi iz saobraćajnog znaka
        kada B je_na_glavnom_putu i A ne je_na_glavnom_putu
        onda A_propusta_B
    }
    pravilo "Tramvaj" clan 47 stav 5 {
        kada B je_tramvaj i A ne je_tramvaj
        onda A_propusta_B
    }
    pravilo "Desna strana" clan 47 stav 3 {
        kada B dolazi_sa_desne_strane
        onda A_propusta_B
    }
    pravilo "Levo skretanje" clan 47 stav 4 {
        kada A skrece_levo i B dolazi_iz_suprotnog_smera i B ne skrece_levo
        onda A_propusta_B
    }
}
```

U drugoj situaciji rešenje nije navedeno, a alat ga sam određuje: **2, 1, 3**. Vozila 1 i 3 propuštaju tramvaj, a vozilo 3 propušta i vozilo 1, jer skreće levo, a vozilo 1 mu dolazi iz suprotnog smera.

Provere se dešavaju u dva trenutka. `ocekuj` se proverava nad samim opisom, pre generisanja, pa autor odmah saznaje ako se njegovo rešenje ne slaže sa pravilima. Odgovor učenika proverava se kasnije, u generisanoj vežbi.

U vežbi učenik klikće vozila redom kojim prolaze. Ako u prvoj situaciji odgovori `1, 2, 5, 4, 3`, dobija objašnjenje:

```text
Redosled nije ispravan.
Vozilo 1 mora da propusti vozilo 4, jer je vozilo 4 na putu sa prvenstvom prolaza.

Ispravan redosled: 2, 5, 4, 1, 3
```

Autor ne mora da crta sliku, određuje rešenje ni da piše objašnjenje. Sve to sledi iz opisa situacije.

## Semantičke provere

**Greške u situaciji:**

- dva vozila imaju isti broj;
- vozilo je na kraku koji ne postoji ili skreće u njega;
- glavni put nema tačno dva kraka;
- na istom prilazu su dva znaka;
- očekivani redosled nije ispravan.

**Greške u pravilima:**

- putanje dva vozila se ukrštaju, a nijedno pravilo ne određuje ko ima prednost;
- isto pravilo traži da oba vozila propuste jedno drugo.

**Upozorenja:**

- pravila ne određuju ko prolazi prvi, jer vozila čekaju jedno drugo u krug;
- pravilo se ne primenjuje ni u jednoj situaciji u zbirci.

## Obim

Osnovna verzija podržava jednu raskrsnicu sa tri ili četiri kraka, znakove, kolone vozila, automobil, autobus, trolejbus, tramvaj i vozila sa uključenim plavim svetlom. Razvijaćemo je ovim redom:

1. automobili, znakovi, glavni put, desna strana i levo skretanje, od opisa do jednostavne vežbe;
2. tramvaj, plavo svetlo i kolone vozila;
3. radni list, nasumične situacije i potpuna podrška za editor.

Ako ostane vremena, dodaćemo semafore, kružni tok i pešake.

Početni fajl sa pravilima biće zasnovan na Zakonu o bezbednosti saobraćaja na putevima Republike Srbije. Pravila su pojednostavljena za potrebe vežbanja: `plavo_svetlo` označava vozilo sa prvenstvom prolaza koje daje propisane posebne znakove, što po zakonu po pravilu uključuje i sirenu. Alat ne zamenjuje obuku u auto-školi.

## Podela posla

| Oblast | Ana Poparić | Marija Mandić |
| --- | --- | --- |
| Jezik | Jezik za situacije (`.prolaz`) | Jezik za pravila (`.pravila`) |
| Semantičke provere | Provere situacija | Provere pravila i očekivanog redosleda |
| Obrada modela | Crtanje raskrsnice i putanja vozila | Računanje redosleda i objašnjenja |
| Generisani sadržaj | Interaktivna HTML vežba | Radni list i nasumične situacije |
| Podrška za VS Code | Bojenje sintakse | Dopuna koda i prikaz grešaka |

Zajedno radimo povezivanje dva jezika, početnu zbirku zadataka, testove, pakovanje i dokumentaciju.
