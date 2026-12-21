# Kontext práce: LC filtr a regulace proudu můstkového měniče

Poslední aktualizace: 2026-12-21. Dokument slouží k navázání dalšího rozhovoru.

## Cíl a poslední domluva

Uživatel navrhuje regulaci můstkového měniče s výstupním LC filtrem. Zátěž může být
od tvrdého protinapětí (baterie) přes odpor až po rozpojený výstup. Zajímá jej odezva
proudu na skok reference 0 → 1 A, rozptyl chování podle zátěže a dosažení napěťových
mezí můstku. Chce interaktivní notebooky pro porovnání koncepcí.

Nyní zkoumáme pouze proudovou smyčku PI s dopřednou kompenzací měřeného napětí
kondenzátoru. D složka není potřebná. Nadřazená napěťová smyčka byla doporučena
pro budoucí CC/CV provoz, ale uživatel zatím výslovně chtěl jen proudovou smyčku.

Poslední technické upřesnění uživatele: **MFB je paralelní proudová větev, nikoli
filtr v sérii s měřením proudu pro PI.** Jeho účelem je tlumit rezonanční překmit
LC i při přímém nastavení střídy. Bylo ověřeno, že notebooky tuto topologii respektují.
Ve variantách s MFB je však MFB aktivní i při zapnuté regulaci PI; žádné automatické
vypnutí při přechodu z ručního řízení do PI není implementováno.

## Soubory

### `LC_aktivni_tlumeni.ipynb`

Původní notebook: odvození LC s aktivním tlumením, frekvenční amplitudové
charakteristiky, virtuální odpor MFB, přepočet na zesílení signálové cesty a kontrola
pólů bez zpoždění. Nemá hlavní PI proudovou smyčku; vstup odpovídá přímému napěťovému
požadavku / řízení střídy a MFB se od něj odečítá.

Uživatel se nejprve ptal, zda ve výpočtu pólů chybí C. Nechybí: používá se normalizace
p = s/ω0, f0 = 1/(2π√(LC)), Z0 = √(L/C), rv = Rv/Z0. Pro a = f_bp/f0 a b = a/Q
jsou koeficienty normalizovaného polynomu `[1, b, 1+a*a+rv*b, b, a*a]`.
Při změně C a ponechání rv se mění i skutečné Rv; při pevném Rv je nutné rv přepočítat.

Při kontrole byla opravena nesjednocená jména `K_gi` → `K_mi` a `Utri_pp` → `U_tripp`.
Při posledním čtení tyto opravy v souboru zůstávají. Parametry přepočtu zesílení
předpokládají konkrétní zisky měření a PWM; nejsou automatickým ověřením hardwaru.
Aktuálně zde U_dc = 50 V, zatímco oba novější proudové notebooky mají 350 V.

### `LC_PID_proudova_smycka.ipynb`

Samostatný notebook s původní proudovou regulací PID/PI a paralelním MFB.
Obsahuje volitelné filtrované D, režimy zátěže `unloaded`, `resistor`, `back_emf`,
zpoždění, skutečnou saturaci můstku, grafy a interaktivní ovládání.

Funkce: `delay_block`, `closed_loop`, `simulate`, `plot_response`.
Výstup `simulate` je `(t, y, poles, states)`; při `return_info=True` je přidán slovník
`info`. Sloupce y: I_L [A], Uc, řízení před MFB, skutečné Um, požadované Um [V].
Info obsahuje první přiblížení k limitu, první dosažení meze, intervaly a dobu saturace.

**Známý aktuální problém GUI:** při posledním čtení je v buňce widgetů překlep
`widgets.HBox([dela20y, delay_number])`; správné jméno vytvořeného widgetu je `delay`.
V uložených výstupech je i odpovídající NameError. Výpočetní funkce jsou na tomto
překlepu nezávislé. Při posledních úkolech se původní notebook záměrně neměnil;
při další práci s jeho GUI je vhodné tento konkrétní překlep opravit a znovu ověřit Run All.

### `LC_PI_predkompenzace_Uc.ipynb`

Nejnovější samostatný notebook s PI, měřením Uc a přímým porovnáním tří struktur:

| Klíč varianty | Popis | Dopředná kompenzace měřeného Uc | MFB |
|---|---|---|---|
| `previous` | Původní PI + MFB | ne | ano |
| `isolated` | PI + MFB + Uc | ano | ano |
| `new` | Nový PI + Uc | ano | ne |

Pro zachování původního hardwarového MFB a přidání měřeného Uc je správným
srovnáním **`isolated` proti `previous`**. Změna `previous` → `new` zahrnuje také
odstranění MFB, takže rozdíl nelze připisovat pouze dopředné kompenzaci.

Funkce: `closed_loop_pi`, `simulate_pi`, `compare`, `plot_comparison`.
`compare` vrací slovník výsledků jednotlivých variant. Sloupce y: I_L [A], Uc,
řízení před MFB, skutečné Um, požadované Um, měřené Uc [V]. Všechny varianty
mají stejné Kp, Ki, zátěž, UDC a nastavení zpoždění. Zisky se automaticky neladí.

Měření Uc je výchozí ideální. Volitelně lze vložit dolní propust prvního řádu
s jednotkovým DC zesílením a mezní frekvencí `measurement_hz`; hodnota 0 znamená
ideální měření. V GUI se filtr zapne vypnutím volby „Ideální měření Uc“.
Samostatný šum, chyba zesílení ani samostatné dopravní zpoždění snímače zatím nejsou.

Čtyři grafy: proud, napětí kondenzátoru (případně i měřené), skutečné a požadované
napětí můstku, zbývající napěťová rezerva. Tabulka: konečný proud, IAE, překmit,
první náběh 10–90 %, první přiblížení a dosažení meze a doba na mezi.
Póly nesaturovaných modelů jsou ve sbalitelném výpisu.

## Parametry a topologie

- L = 2 × 680 µH = 1,36 mH; C = 4 × 2,2 µF = 8,8 µF.
- f0 ≈ 1454,82 Hz; Z0 ≈ 12,4316 Ω.
- MFB: f_bp = 1455 Hz, Q = 0,5, Rv = Z0.
- Proudové notebooky: výchozí UDC = 350 V, Kp = 20 V/A, Ki = 200000 V/(A·s).
- Kp a Ki jsou přepočteny na výkonovou stranu, nejsou bezrozměrnými zisky OZ.
- Výchozí okno nového porovnání je 2 ms, aby bylo dobře vidět chování před saturací;
  delší okno, například 5 ms, ukáže vyčerpání rezervy nezatíženého výstupu.

Bez zpoždění a saturace, ve variantě s paralelním MFB:

```text
e = I_ref − I_L
v_PI = Kp*e + Ki*integral(e dt)
u_MFB = Zv(s)*I_L
U_M,req = u_FF + v_PI − u_MFB
```

PI tedy dostává přímo I_L, nikoli výstup MFB. MFB je samostatná větev se záporným
znaménkem v řízení můstku. Jeho účinek se s účinkem PI může vzájemně ovlivňovat,
přestože jsou větve paralelní.

Nová varianta bez MFB má `u_FF = Uc_measured`. Při ideálním měření, nulovém zpoždění
a bez aktivní saturace se v rovnici `L*di/dt = Um − Uc` napětí Uc vyruší a dostaneme
`L*di/dt = v_PI`. Proudový přenos je

```text
I_L / I_ref = (Kp*s + Ki) / (L*s² + Kp*s + Ki).
```

Tato nezávislost proudové odezvy na zátěži platí pouze za uvedených podmínek.
Zpoždění, filtrace měření a saturace ideální vyrušení narušují.

## Zátěže, počáteční stavy a limity

- Nezatížený LC: počáteční proud i napětí jsou nulové. Proud tlumivkou nabíjí C;
  nelze trvale držet nenulový DC proud při omezeném napětí. Nenulový proud znamená
  rampu Uc; ani dobře fungující proudová smyčka tento fyzikální limit neodstraní.
- Odpor: paralelně ke kondenzátoru, `C*dUc/dt = I_L − Uc/R_load`.
- Protinapětí: ideální zdroj E přímo paralelně k C, Uc = E **od prvního vzorku**.
  Proud kondenzátorem je nulový, mění se proud tlumivkou podle `L*di/dt = Um − E`.
  Vnitřní odpor zdroje je nulový; nejde o pouhý odpor blížící se nule bez zdroje.
- U baterie začínáme s I_L = 0 a nabitým kondenzátorem Uc = E. Pevná předkompenzace
  E je již v předchozím řešení a ve všech srovnávaných variantách. Pro |E| ≤ UDC
  je před skokem Um = E ustáleným pracovním bodem. Při |E| > UDC není udržitelný.
- U ideální baterie samotné doplnění dynamicky měřeného Uc nezmění `previous`
  proti `isolated`, protože Uc je konstantní a E již bylo kompenzováno.
- Výstup můstku je skutečně omezen `Um = clip(Um_req, −UDC, +UDC)` a toto napětí
  vstupuje do diferenciálních rovnic. Nejde pouze o oříznutí kreslené křivky.
  Úbytky na spínačích se ignorují. Uc se samostatně na UDC neomezuje.
- Práh přiblížení je výchozí 95 % UDC, nastavitelný. První dosažení prahu a meze
  hledá integrátor jako události; intervaly saturace se rovněž vyhodnocují.
- **Anti-windup není implementováno** v žádné z porovnávaných struktur. Při saturaci
  se integrační složka může hromadit. Pro férové srovnání je to společné všem.

## Zpoždění a numerika

Používá se normalizovaný čas τ = ω0*t a napětí normalizované Z0. Dynamické stavy
umožňují zachovat vnitřní módy. Nelineární průběhy integruje SciPy `solve_ivp`
metodou Radau, s detekcí událostí a analytickým Jacobianem po částech. Grafy mají 4001 vzorků.

Td v µs má dvě umístění:

- `damping`: jen ve větvi MFB, odpovídá původnímu notebooku aktivního tlumení.
  U nového PI bez MFB nemá žádný účinek.
- `bridge`: zpozdí součet řízení PI, přírůstkové dopředné kompenzace a záporného MFB.
  Pro novou koncepci je to výchozí volba. Konstantní pracovní bod baterie E je
  přítomný již před skokem, nikoli zapnutý až v t = 0.

Zpoždění je aproximováno diagonální Padé aproximací řádu 3 nebo 5; při Td = 0
není blok vložen. Není to přesné dopravní zpoždění: zejména před Td může být odezva
nevěrná či opačného znaménka. Saturace je za aproximovaným zpožděním. Doporučené
zkušební hodnoty Td jsou 0, 8,33 a 16,67 µs; pro nenulové Td porovnat oba řády.
Póly se vždy týkají **nesaturovaného lineárního modelu**, případně jeho Padé aproximace.

## Dosavadní ověření

Při implementaci byly provedeny numerické a funkční kontroly:

- Normalizovaný polynom pólů aktivního tlumení proti stavovému modelu.
- Přenosy proudové smyčky proti nezávislým frekvenčním vzorcům pro různé zátěže,
  větve zpoždění, řády Padé, PI/PID a měřicí filtr.
- Stavové simulace proti nezávislé integraci ve fyzikálním čase, včetně MFB,
  integrátoru, měření Uc a saturace.
- Saturace obou polarit, analytická odezva P regulace s omezením, fyzikální rovnice
  tlumivky, časy vstupu a výstupu ze saturace a konvergence při zpřísnění tolerancí.
- Pevné Uc = E od t = 0, případy E blízko UDC, E = UDC a nedosažitelný pracovní bod.
- Padé řádu 5 proti nezávislé simulaci přesného zpoždění metodou kroků po počátečním ději.
- V nejnovějším notebooku shoda `previous` s výpočetními funkcemi předchozího
  notebooku včetně saturace a zpoždění.
- V ideálním nesaturovaném případě shoda proudu nového PI + Uc napříč zátěžemi
  i s analytickým přenosem výše; samostatný režim P bez integrační složky.
- Spuštění nového notebooku v čistém Jupyter kernelu, grafy, tabulky a změny widgetů.

Pomocné generační a validační skripty byly po ověření odstraněny; nejsou součástí
repozitáře. Předchozí tvrzení o ověřeném běhu GUI neznamená, že později uložená
verze nemůže obsahovat překlep; aktuální známá výjimka `dela20y` je uvedena výše.

## Jak příště navázat

1. Přečíst tento soubor a aktuální obsah notebooků; zachovat uživatelské změny.
2. Za hlavní srovnávací notebook vzít `LC_PI_predkompenzace_Uc.ipynb`.
3. Rozlišovat přidání měřeného Uc při zachování MFB od úplného odstranění MFB.
4. Při interpretaci rozpojeného výstupu oddělit kvalitu sledování proudu od
   nevyhnutelného nabíjení kondenzátoru a vyčerpání napěťové rezervy.
5. Možné další směry podle požadavku uživatele: naladění PI, realistický přenos
   měření/zpoždění, anti-windup, dynamika zátěže či později nadřazené napěťové omezení.
   Žádný z těchto dalších kroků zatím není novým zadaným úkolem.

Notebooky vyžadují numpy, scipy a matplotlib; pro ovládání ipywidgets a IPython.
Při změně definic používat Restart Kernel → Run All. V testovacím prostředí Windows
bylo pro čistý Jupyter kernel užitečné nastavit JUPYTER_DATA_DIR, JUPYTER_CONFIG_DIR,
JUPYTER_RUNTIME_DIR a IPYTHONDIR do dočasného pracovního adresáře.
