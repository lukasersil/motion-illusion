# Optická iluze z vlastního obrázku

V pohybu uvidíš kočku. Jakmile se čárky zastaví, zkus najít její oči. Po pěti sekundách se ukázka na chvíli zastaví sama.

![Barevné čárky v pohybu tvoří kočičí hlavu. Na pauze tvar splývá s pozadím.](./ukazka.gif)

**[Otevřít generátor](https://lukasersil.github.io/motion-illusion/)** · [Prompt pro Codex](#prompt-pro-codex)

## V prohlížeči stačí jeden obrázek

1. Otevři [generátor](https://lukasersil.github.io/motion-illusion/) a klikni na **Vybrat obrázek**. Můžeš také přetáhnout PNG, JPG nebo WebP přímo na stránku.
2. V náhledu klikni na **Pozastavit**. Pokud motiv za pohybu dobře poznáš a při pauze splyne s pozadím, máš hotovo.
3. Klikni na **Vytvořit video · 12 s**. Nech kartu v popředí, dokud se neobjeví tlačítko **Stáhnout**. Ulož video.

Obrázek zůstane ve tvém zařízení. Vše počítá prohlížeč, takže můžeš začít bez přihlášení. Pro použití offline si stáhni [celý projekt jako ZIP](https://github.com/lukasersil/motion-illusion/archive/refs/heads/main.zip), rozbal ho a otevři `index.html`.

### Jak získat čitelný výsledek

Nejlépe funguje velký motiv s výrazným obrysem, třeba logo, silueta zvířete nebo kreslená tvář. U fotky pomůže oříznout zbytečné okraje a použít jednoduché pozadí.

- **Motiv se v pohybu ztrácí?** Klikni na **Odhalit motiv**. Posuň **Práh jasu**, dokud v černobílém náhledu jasně nerozeznáš hlavní tvar. Pak klikni na **Zpět k iluzi**. U jednobarevného PNG s průhledným pozadím se použije přímo silueta.
- **Chceš, aby obrázek zůstal vidět i na pauze?** Ulož první video, zaškrtni **Zvýraznit motiv barvami** a vytvoř druhé. U obrázků s průhledným pozadím nejlépe vyniknou původní barvy.
- **Potřebuješ rozhýbat ruce, oči nebo křídla?** Generátor pohybuje čárkami podle pevné předlohy. Pro animaci konkrétních částí použij druhý postup níže.

Výsledkem je tiché video na výšku v rozlišení **1080 × 1440 px**. Generátor nejprve zkusí vytvořit MP4 s 30 snímky za sekundu. Podle možností prohlížeče může místo toho nabídnout záznam ve WebM. Pro MP4 můžeš použít i postup přes Codex.

## Prompt pro Codex

1. Otevři v Codexu nový chat a přilož obrázek jako soubor. Nejlépe funguje jeden výrazný motiv na průhledném nebo jednobarevném pozadí.
2. Zkopíruj celý blok níže a odešli ho spolu s obrázkem. Pokud chceš rozhýbat část motivu, dopiš jednu větu o pohybu.
3. Po dokončení otevři `iluze.mp4`. Během přehrávání bys měl motiv poznat. Zastav video na několika různých místech a zkus ho najít znovu.

```text
Z přiloženého obrázku vytvoř optickou iluzi, ve které je motiv rozeznatelný jen
díky pohybu (motion-defined form). Napiš a spusť kód a odevzdej dvě hotová
videa.

Zachovej podobu motivu z obrázku. Odděl ho od pozadí, vycentruj ho a nech po
stranách malý okraj. Hlavní motiv má zabírat přibližně 85 až 90 % dostupné šířky
nebo výšky. Zachovej poměr stran. Kamera, měřítko a poloha motivu zůstanou pevné
po celou dobu.

Vytvoř neviditelnou masku. U kresleného obličeje do ní zahrň siluetu, oči,
zorničky a úsměv. Zjednoduš detaily tak, aby byly čitelné i na mobilu.

Na tmavé ploše 1080 × 1440 px vytvoř dvě nezávislé sady po zhruba 23 500 náhodně
natočených krátkých čárkách. Pro obě použij stejnou hustotu, rozměry, jas a
poměr červené, zlaté, tyrkysové, modré a krémové. Délka čárek je přibližně 9 až
20 px, tloušťka 3 až 6 px. Výchozí polohy a barvy vylosuj jen jednou.

První sadu posouvej doprava o 3 px za snímek a druhou stejně rychle doleva. Po
překročení okraje přenes čárku na opačnou stranu. Z první sady vykresli celé
čárky se středem uvnitř masky, z druhé celé čárky se středem venku. Obě sady
kresli v promíchaném pořadí. Obrys masky nesmí být při pauze vidět. Pokud jsem
popsal pohyb konkrétní části, animuj pouze odpovídající část masky.

Vyrenderuj 360 snímků při 30 fps jako plynulou 12sekundovou smyčku bez zvuku.
Exportuj přes FFmpeg do MP4, H.264, yuv420p, CRF 18, faststart.

1. iluze.mp4 — motiv prozrazuje pouze pohyb.
2. kontrast.mp4 — stejný pohyb čárek, motiv zvýrazni původními barvami a ztlum
pozadí.

Zkontroluj výsledek po kompresi na šířce 360 px, několik náhodných zastavených
snímků a přechod z posledního snímku na první. Oprav případné chyby a vrať oba
soubory.
```

**Volitelné zadání pro pohyb rukou**

> Zabírej obličej zblízka. Po obou stranách dole nakresli dvě malé ruce se zdviženými prostředníčky. Jedna se lehce zvedá, zatímco druhá klesá. Celý pohyb zopakuj každé tři sekundy. Velikost hlavy i rukou zůstává stejná.

## Proč motiv zmizí

Čárky uvnitř motivu putují doprava, čárky v okolí doleva. Oko spojí prvky se společným směrem do jednoho tvaru. Při pauze tahle informace zmizí. Proto je důležité, aby na obou stranách obrysu byly stejně husté a stejně barevné čárky.

Při rychlosti tři pixely za snímek urazí každá vrstva za 360 snímků přesně 1080 pixelů. To je šířka videa, takže další přehrání začne ve stejné poloze.
