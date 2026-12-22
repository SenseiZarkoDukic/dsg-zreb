# DSG • ŽREB

Aplikacija za žreb i vođenje turnira **Decisive Strike Gym**. Ceo alat je jedan fajl (`index.html`), radi u pregledaču i ne treba mu server.

Javna adresa: https://senseizarkodukic.github.io/dsg-zreb/

## Šta radi

- **Turniri po sportu.** Svaki turnir ima svoj šablon: Grappling, MMA, UFC video igra ili Drugo. Šablon popunjava broj i trajanje rundi, načine pobede i predložene težinske kategorije, a sve može da se promeni u Podešavanjima turnira.
- **Kategorije.** Unutar turnira dodaješ kategorije, a dve susedne mogu da se spoje u jednu.
- **Kostur.** Za svaku kategoriju pravi se kostur borbi, sa borbom za 3. mesto ili dve bronze bez borbe.
- **Raspored borbi.** Borbe su numerisane i raspoređene po borilištima. Podrazumevano je jedno borilište, a može ih biti i više.
- **Rezultati.** Upisuješ pobednika i način pobede, a tabela rezultata se pravi sama. Rezultati mogu da se preuzmu kao CSV ili Excel, ili da se odštampaju.

## Unos takmičara

Jedan takmičar po redu, a klub posle zareza:

```
*Petar Antić, DSG
Vuk Bogdanović, Sever
Lazar Cvetić, DSG
```

Zvezdica na početku reda znači da je takmičar nosilac.

## Kako žreb spaja parove

- Takmičari se mešaju slučajno.
- Nosioci idu na standardna mesta u kosturu, da se ne sretnu rano.
- Takmičari istog kluba stavljaju se što dalje jedni od drugih.
- Slobodni prolazi idu nosiocima, najviše jedan po borbi.

## Gde se čuvaju podaci

Sve ostaje u pregledaču na uređaju na kom je aplikacija otvorena. Ništa se ne šalje na internet. Spolja se učitavaju samo Google fontovi, a bez interneta aplikacija koristi obične fontove.

Za prelazak na drugi računar ili pregledač napravi rezervnu kopiju u kartici **Turniri** (fajl `zreb-rezervna-kopija.json`) i učitaj je na drugom uređaju.

## Fajlovi

```
index.html   # aplikacija
404.html     # stranica za nepostojeću adresu
logo.png     # logo kluba
README.md    # ovaj fajl
```

Stranicu objavljuje GitHub Pages sa grane `main`, iz korena repoa. Svaka izmena na `main` objavljuje se sama za minut-dva.

## Napomena

Ovaj projekat je privatni alat za **Decisive Strike Gym** i nije namenjen javnoj distribuciji bez odobrenja.
