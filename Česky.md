# Česká dokumentace Red Hat Masáží

## Obsah
* [Uživatelé](https://github.com/redhat-massages/rh-massages/wiki/Česky#uživatelé)
  * [Nastavení účtu](https://github.com/redhat-massages/rh-massages/wiki/Česky#nastavení-účtu)
  * [Zapisování masáží](https://github.com/redhat-massages/rh-massages/wiki/Česky#zapisování-masáží)
  * [Správa navolených masáží](https://github.com/redhat-massages/rh-massages/wiki/Česky#správa-navolených-masáží)
* [Masérky a maséři](https://github.com/redhat-massages/rh-massages/wiki/česky#masérky-a-maséři)
  * [Tvorba a správa masáží](https://github.com/redhat-massages/rh-massages/wiki/Česky#tvorba-a-správa-masáží)
  * [Zobrazení rozpisu](https://github.com/redhat-massages/rh-massages/wiki/Česky#zobrazení-rozpisu)
* [Administrátoři](https://github.com/redhat-massages/rh-massages/wiki/Česky#administrátoři)
  * [Správa budov a masáží](https://github.com/redhat-massages/rh-massages/wiki/Česky#správa-budov-a-masáží)
  * [Procházení starších masáží](https://github.com/redhat-massages/rh-massages/wiki/Česky#procházení-starších-masáží)

Mějte prosím na paměti, že tato stránka by měla sloužit pouze jako obecný návod. Taktéž se předpokládá, že představené vlastnosti portálu si sami vyzkoušíte. Pokud ovšem silně věříte, že by návod měl být detailnější, dejte nám prosím vědět vytvořením [issue](https://github.com/redhat-massages/rh-massages/issues)!

## Uživatelé

### Nastavení účtu

Na stránce nastavení máte možnost si nastavit svůj Red Hat Massages účet.

![Stránka Nastavení](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/settings.png)

Momentálně podporujeme pouze nastavení notifikací. Zaškrtněte jej, pokud chcete dostávat e-mailové notifikace při změnách zapsaných masáží (například pokud masér změní její délku). Rovněž budete notifikováni po vypsání nového rozpisu masáží.

Portál je také propojen s Keycloak účtem. Využijte odkazu Profil pro jeho nastavení.

### Zapisování masáží

Na stránce Masáže si můžete zapisovat termíny vypsaných masáží.

V prvé řadě je nutné vybrat správnou budovu pomocí záložek v horní liště. Můžete si také přednastavit zobrazení pouze volných masáží.

![Záložky budov](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/facility_tabs.png)

Po vybrání příslušně budovy můžete prohlížet její masáže v kalendáři umístěném níže:

![Kalendář](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/calendar.png)

Pro zobrazení minilišty, klikněte na požadovanou masáž. Následně máte možnost si masáž zapsat pomocí tlačítka s fajfkou (pro odhlašování masáže se mění křížek). Pokud kliknete na tlačítko s ikonou kalendáře, dojde nejen k zapsání, ale také k vytvoření vzorové události pro Google Calendar.

Dvojklikem na masáž si zobrazíte detailní popis dané masáže, což je výhodně pokud se rozhodnete přepnout do kalendářního režimu Měsíc, kde jsou skryty přesné časy masáží.

Věnujte také pozornost barevnému označení masáží – volné masáže jsou zelené, masáže, kde jste zapsaným klientem, jsou oranžové a&nbsp;zbylé masáže jsou červené.

### Správa navolených masáží

Samozřejmě existuje možnost spravovat zapsané masáže ve výše zmíněném kalendáři, ovšem pro někoho může být jednodušší navštívit stránku Moje Masáže, kde můžete spravovat specializovaný seznam všech zapsaných masáží.

![Moje Masáže](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/my_massages.png)

Kliknutí na název masáže vyvolá podrobný dialog události:

![Dialog masáže](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/massage_dialog.png)

## Masérky a maséři

### Tvorba a správa masáží

S masérskými pravomocemi máte rozdílné možnosti na stránce masáží – můžete upravovat a mazat vámi poskytované masáže, ale ztrácíte možnost si masáže zapisovat pro sebe. Změny odráží i tlačítka zobrazená po kliknutí na jednotlivé masáže, jelikož jsou nahrazena za tlačítka umožňující správu dané masáže. Správa je také dostupná v detailním menu, tedy po dvojkliku na příslušnou masáž. Nemáte ovšem možnost měnit masáže jiných masérek či masérů.

Horní lišta je také mění podle příslušných práv:

![Masérská lišta](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/masseur_toolbar.png)

Tlačítko Vybírat přepíná mezi standardním a výběrovým módem kalendáře. Ve výběrovém módu jíž samostatná kliknutí na masáže nezobrazují tlačítka akcí, nýbrž přidají dané masáže do výběru. Vybrané masáže lze jednotně odstranit za pomoci tlačítka Smazat vybrané. Pro rychlejší odstraňování můžete do výběru přidat všechny vaše masáže ve zvolený den, a to v pohledu po týdnech, kliknutím na datum v nadpisu sloupce.

Následuje rozpis masáží. Jedná se o tlačítko, které otevře dialog s nastavením. Zpočátku můžete nastavit pouze délku vytvářených masáží, délku minimální přestávky mezi dvěma masážemi a kdy chcete masáže vytvořit. Následující nastavení však může být složitější na pochopení.

![Rozpis](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/schedule.png)

Zaprvé si všimněte tlačítek Importovat a Exportovat. Jedná se totiž o tlačítka, která Vám umožní zadaný rozpis v budoucnosti prakticky zopakovat.

Samotný rozpis můžete nastavit využitím dolního formuláře, který se zobrazuje pro libovolný z nabízených dní. Je možné data ve formuláři použít pro více dní najednou zvolením zdrojového dne ve výběrové kolonce Stejně jako, případně můžete pomocí přepínače Ignorovat vynutit přeskočení daného dne při tvorbě masáží.

Jakmile si zvolíte své pracovní dny (dny, ve kterých chcete vytvořit určitý počet masáží), je vhodné přidat do formuláře informace o vaší směně pro zvolené dny. Nastavení směny umožňují zbývající pole formuláře, ve kterých se volí začátek a konec směny a také případné přestávky, pro které lze nastavit nejen začátek a konec, ale i jejich počet. Celý proces poté funguje jednoduše – podle nastavení masáží na předchozí stránce dialogu se vytvoří pro každý navolený den týdne nové masáže tak, aby byly v rozmezí zadané směny a mimo zadané přestávky. Při tvorbě se vždy prochází buď zbylé dny aktuálního měsíce, nebo všechny dny měsíce nadcházejícího (vybírá se v&nbsp;rámci úvodního nastavení rozpisu).

Po dokončení nastavení už stačí kliknout na tlačítko Vytvořit a ideálně si vytvořený rozpis pro jistotu zkontrolovat přímo v kalendáři masáží.

Je-li to žádoucí, můžete tvořit i samostatné masáže. K samostatné tvorbě slouží tlačítko Nová masáž, které zobrazí jednoduchý dialog s&nbsp;nastavením nové masáže. V týdenním režimu kalendáře masáží můžete dialog vyvolat i tahem přes požadované časové rozpětí v&nbsp;kalendáři.

![Dialog pro tvorbu masáží](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/add_massage_dialog.png)

### Zobrazení rozpisu

Pokud si budete potřebovat zkontrolovat aktuální rozpis, máte celkem dvě možnosti. Určitě můžete přímo procházet kalendář masáží, ovšem máte také možnost navštívit stránku Moje masáže. Vzhledem k tomu, že nemůžete být klientem žádné z masáží, byla stránka zapsaných masáží lehce přepracována a nyní zobrazuje seznam všech vašich nadcházejících masáží, seřazený podle data.

![Masérský rozpis](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/masseur_schedule.png)

Pozornost věnujte i tomu, že (stejně jako normální uživatel portálu) stále můžete na této stránce seznam svých masáží vytisknout.

## Administrátoři

### Správa budov a masáží

Jako administrátor můžete navštívit stránku Budovy, na které probíhá správa budov aktivních uvnitř portálu. Jedná se o proces podobný správě masáží.

![Budovy](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/facilities.png)

Nutností je, aby byla v prvé řadě vytvořena alespoň jedna budova, ve které se mohou tvořit masáže. Při případné správě masáží máte podobné možnosti jako masérky a maséři. Získáváte však vyšší práva a máte tedy možnost měnit masáže bez ohledu na to, ke komu je přiřazena. Pokud nesdílíte masérská práva, můžete si masáže taktéž zapisovat.

### Procházení starších masáží

Mimo stránky budov se vám také zpřístupní Archiv masáží. V archivu naleznete kalendář obsahující staré masáže, který si můžete libovolně procházet, případně jej i promazat pomocí tlačítek v horní liště. Archivované masáže však nelze editovat, pouze odstraňovat.

![Archiv masáží](https://github.com/redhat-massages/rh-massages/blob/master/wiki/cz/archive.png)