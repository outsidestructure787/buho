<p align="center"><img src="icons/icon-192.png" width="96" alt="Búho"></p>

<h1 align="center">Búho</h1>

<p align="center">
Registre del nadó: son, preses i bolquers<br>
<b>Funciona sense connexió</b>
</p>

<p align="center">
<a href="README.md">Español</a> ·
<a href="README.en.md">English</a> ·
<a href="README.zh-CN.md">简体中文</a> ·
<a href="README.hi.md">हिन्दी</a> ·
<a href="README.pt.md">Português</a> ·
<a href="README.ja.md">日本語</a> ·
<a href="README.de.md">Deutsch</a> ·
<a href="README.id.md">Bahasa Indonesia</a> ·
<a href="README.ru.md">Русский</a> ·
<a href="README.fr.md">Français</a> ·
<a href="README.it.md">Italiano</a> ·
<b>Català</b>
</p>

<p align="center"><b>▶ App: <a href="https://outsidestructure787.github.io/buho/">outsidestructure787.github.io/buho</a></b> · versió 0.5.4</p>

---

## Què és Búho
Búho és una app per apuntar amb un sol toc el que fa el nadó: quan s'adorm i quan es desperta, les preses (pit, biberó o treullet), els bolquers i coses com el pes, la temperatura o els medicaments. Està pensada per fer-la servir mig adormit a les 3 de la matinada, amb botons grans, mode fosc i una sola mà.

Funciona sense cobertura: el que apuntes es desa al mòbil al moment. Si la voleu fer servir dues persones, cadascuna des del seu mòbil, es pot connectar a un full de Google perquè els mòbils es posin al dia sols quan hi hagi senyal. Serveix per a Android, iPhone i ordinador, no cal passar per cap botiga d'aplicacions i és gratuïta.

Les dades són teves. Búho no té servidors propis: el que apuntes és al teu mòbil i, si actives la sincronització, en un full de càlcul del teu compte de Google.

L'app està en català, castellà, anglès, francès, portuguès, italià i alemany. Segueix l'idioma del mòbil; el pots canviar a *Ajustos → Configuració → Idioma*.

## Què necessites
- **Per fer-la servir en un sol mòbil:** només el mòbil. Són dos minuts (pas 1).
- **Per fer-la servir en dos mòbils o més:** un compte de Google (el de Gmail serveix) i un ordinador durant uns 15 minuts, una sola vegada (pas 2). Des del mòbil també es pot, però l'editor de Google és incòmode en una pantalla petita.
- **Per veure les visites del pediatre i rebre avisos de medicació:** el mateix que al pas 2 i un calendari de Google. Són 5 minuts més (pas 3).

No cal saber programar. Cal copiar i enganxar un text i prémer uns quants botons, i aquí s'explica cadascun.

## Pas 1. Instal·lar l'app al mòbil
1. Obre aquesta adreça al mòbil: **https://outsidestructure787.github.io/buho/** A Android, amb Chrome. A l'iPhone, amb Safari.
2. Afegeix-la a la pantalla d'inici:
   - **Android (Chrome):** toca els tres punts de dalt a la dreta (⋮) i tria *Instal·la l'aplicació* o *Afegeix a la pantalla d'inici*. Confirma.
   - **iPhone (Safari):** toca el botó de compartir (el quadrat amb una fletxa cap amunt, a baix al centre), baixa una mica i tria *Afegeix a la pantalla d'inici*. Prem *Afegeix*.
3. Tanca el navegador i obre Búho des de la seva icona, l'ull verd. A partir d'ara obre-la sempre des d'allà: així funciona com una app normal, a pantalla completa i sense cobertura.
4. Toca l'engranatge de dalt a la dreta (Ajustos) i omple *Dades del nadó*: nom, data de naixement i sexe. A *Configuració*, escriu qui fa servir aquest mòbil (per exemple, «Mama» o «Papa»). Prem *Desar*.

Ja la pots fer servir. Si només l'ha de fer servir una persona, no necessites res més.

## Pas 2 (opcional). Compartir el registre entre diversos mòbils
Búho desa les dades en un full de càlcul de Google que crees tu. Els mòbils hi envien el que apunten i s'emporten el que han apuntat els altres. Perquè el full i l'app s'entenguin, cal enganxar al full un petit programa (un «script») que és en aquest repositori. Es fa una vegada.

### 2.1. Crea el full
A l'ordinador, entra a [sheets.new](https://sheets.new) amb el teu compte de Google. S'obre un full en blanc. A dalt a l'esquerra hi diu *Full de càlcul sense títol*: fes-hi clic i posa-li un nom, per exemple *Búho*.

No cal escriure-hi res. La pestanya on es desen els registres es crea sola la primera vegada que sincronitzis.

### 2.2. Enganxa l'script
1. Obre [l'script en format text](https://raw.githubusercontent.com/outsidestructure787/buho/main/apps-script/Code.gs) en una altra pestanya. Veuràs una pàgina plena de codi. Selecciona-ho tot amb `Ctrl + A` (en Mac, `Cmd + A`) i copia-ho amb `Ctrl + C` (`Cmd + C`).
2. Torna al full. Al menú de dalt, fes clic a *Extensions* i després a *Apps Script*. S'obre una pestanya nova amb l'editor d'scripts de Google.
3. L'editor porta un fitxer anomenat `Codi.gs` (o `Code.gs`) amb unes línies d'exemple (`function myFunction() { }`). Fes-hi clic, selecciona-ho tot (`Ctrl + A`) i esborra-ho fins que quedi buit.
4. Enganxa el codi que has copiat (`Ctrl + V`). La primera línia comença per `/**` i l'última és una clau de tancament: `}`.
5. A dalt a l'esquerra hi diu *Projecte sense títol*. Si vols, canvia-ho per *Búho*.
6. Desa amb la icona del disquet o amb `Ctrl + S`.

Si al menú *Extensions* no apareix *Apps Script*, segurament estàs amb un compte de feina o d'una escola que el té bloquejat. Fes servir un compte personal de Gmail.

### 2.3. Crea la teva clau
La clau és una contrasenya que només coneixeran els vostres mòbils. Sense ella, ningú més pot llegir ni escriure al full. Va en un fitxer a part perquè no es perdi quan actualitzis l'script.

1. A la columna esquerra de l'editor, al costat de *Fitxers*, prem el **+** i tria *Script*. Escriu `Config` i prem Retorn.
2. Esborra el que porti el fitxer nou i enganxa-hi el contingut de [`Config.gs`](https://raw.githubusercontent.com/outsidestructure787/buho/main/apps-script/Config.gs), que són poques línies.
3. Busca la línia `const CLAVE = 'CAMBIA-ESTA-CLAVE';` i canvia només el text `CAMBIA-ESTA-CLAVE` per una clau inventada i llarga. El més fàcil és ajuntar quatre paraules a l'atzar: `girafa-dilluns-torrada-nuvol`. No esborris les cometes ni el punt i coma.
4. Desa (`Ctrl + S`). A la columna esquerra s'han de veure dos fitxers: `Codi.gs` i `Config.gs`.

Apunta la clau en algun lloc: la necessitaràs al mòbil.

### 2.4. Publica l'script
Publicar-lo li dona una adreça d'internet a la qual el mòbil pot enviar les dades.

1. A dalt a la dreta, prem el botó blau *Implementa* (Deploy) i tria *Implementació nova*.
2. Al costat de *Selecciona el tipus* hi ha una roda dentada. Prem-la i tria *Aplicació web*.
3. Omple-ho així:
   - *Descripció:* el que vulguis, per exemple «Búho».
   - *Executa com a:* **Jo** (hi apareix el teu correu).
   - *Qui hi té accés:* **Qualsevol usuari** (Anyone). Cal perquè els mòbils puguin connectar sense iniciar sessió a Google. La clau del pas anterior és el que impedeix que hi entri una altra persona.
4. Prem *Implementa*. Google et demanarà permisos:
   1. Prem *Autoritza l'accés* i tria el teu compte.
   2. Sortirà una pantalla que diu que Google no ha verificat l'aplicació. És normal: l'script l'has enganxat tu i no ha passat per la revisió de Google. Prem *Configuració avançada* i després *Ves a Búho (no segur)*.
   3. Revisa els permisos (veure i editar els teus fulls de càlcul i els teus calendaris) i prem *Permet*. L'script funciona amb el teu compte i només fa el que demana Búho: desar registres en aquest full i, si ho actives, llegir i crear esdeveniments al calendari.
5. Apareix l'*URL de l'aplicació web*, una adreça llarga que comença per `https://script.google.com/macros/s/` i acaba en `/exec`. Prem *Copia* i desa-la. Després prem *Fet*.

Per portar l'adreça i la clau al mòbil, el més còmode és enviar-te-les per correu o per un xat amb tu mateix.

### 2.5. Connecta el primer mòbil
1. A Búho, toca l'engranatge i obre *Configuració*.
2. A *Sincronització amb Google Sheets*, enganxa l'adreça al primer camp i escriu la clau a *Clau d'accés*.
3. Prem *Desar i provar la connexió*. Si tot va bé, surt «Connexió correcta» i a dalt, al costat del títol, hi posa «Sincronitzat».

Torna al full de Google a l'ordinador: hi haurà una pestanya nova amb el que tinguessis apuntat.

### 2.6. Connecta els altres mòbils
Al mòbil que ja funciona, ves a *Ajustos → Configuració* i prem *Compartir la configuració amb un altre mòbil*. Envia l'enllaç a l'altra persona per WhatsApp, Telegram o correu. L'enllaç porta l'adreça i la clau, així que comparteix-lo només amb qui hagi d'apuntar.

- **Si l'altre mòbil és Android:** que instal·li Búho (pas 1) i després obri l'enllaç. L'app es connecta sola.
- **Si l'altre mòbil és un iPhone:** que instal·li Búho (pas 1), copiï l'enllaç i l'enganxi a *Ajustos → Configuració*, al camp *…o enganxa aquí un enllaç de configuració*. Després, *Desar i provar la connexió*. A l'iPhone cal fer-ho així perquè l'app instal·lada no comparteix dades amb Safari.

Que cada persona escrigui el seu nom a *Qui fa servir aquest mòbil?*. Així, al registre es veu qui ha apuntat cada cosa.

### Com es veu el full
Cada registre és una fila de la pestanya `eventos`: data, hora d'inici i de fi, durada (en el son i les preses de pit), tipus, detall, nota i qui l'ha apuntat. El pots filtrar, ordenar o fer-ne gràfics com amb qualsevol full. Les columnes grises del final les fa servir l'app: no les canviïs a mà. Si esborres alguna cosa des de l'app, la fila no desapareix; queda marcada com a esborrada a la columna *borrado*.

## Pas 3 (opcional). Visites del calendari i avisos de medicació
Amb la sincronització funcionant, Búho et pot ensenyar les properes visites (pediatre, llevadora, vacunes) d'un calendari de Google, apuntar-ne de noves i crear avisos amb alarma per a la propera presa d'un medicament.

1. **Tria el calendari.** Pot ser el teu calendari principal o un de compartit només per al nadó, que és el més pràctic si sou dos. Per crear-ne un: a [Google Calendar](https://calendar.google.com), a la columna esquerra, al costat d'*Altres calendaris*, prem **+** → *Crea un calendari*. Comparteix-lo amb l'altra persona si el voleu veure tots dos.
2. **Copia'n l'ID** (no cal si fas servir el principal). A Google Calendar, passa el ratolí per sobre del calendari, prem els tres punts → *Configuració i ús compartit* i baixa fins a *Integra el calendari*. L'*ID del calendari* és un text llarg que acaba en `@group.calendar.google.com`.
3. **Activa'l a Búho:** *Ajustos → Calendari*.
   - Marca *Mostrar les properes visites de Google Calendar*.
   - A *Calendari*, deixa `primary` si és el teu calendari principal, o enganxa l'ID.
   - *Mostrar només esdeveniments que continguin* serveix per no veure tot el teu calendari personal. Per exemple: `pediatre, llevadora, vacuna, revisió`. Si el deixes buit, es veuen tots els esdeveniments.
   - Prem *Desar*. A la pantalla principal apareix la targeta *Properes visites*. Si la toques, pots veure la llista completa o afegir-hi una visita.
4. **Avisos de medicació:** a *Ajustos → Medicació*, afegeix el medicament (nom, dosi, cada quantes hores i, si vols, durant quants dies), activa *Mostrar la medicació a la pantalla principal* i marca *Crear un avís a Google Calendar per a la propera presa*. Cada vegada que premis *Donada*, es crea al calendari un esdeveniment «💊 nom del medicament» a l'hora de la presa següent, amb alarma. Perquè soni, el calendari ha de tenir les notificacions activades a l'app de Google Calendar del mòbil.

L'script llegeix el calendari amb el compte de Google on hi ha el full. Si fas servir el calendari d'una altra persona, ha d'estar compartit amb aquest compte. Si vas muntar la sincronització abans de la versió 0.3.0, primer actualitza l'script (vegeu més avall) i després, a l'editor, tria la funció `autorizar` al desplegable de dalt, prem *Executa* i accepta els permisos del calendari. Finalment, publica la versió nova.

## Si alguna cosa no funciona
- **Diu «La clau no coincideix amb la del full».** La clau escrita al mòbil no és exactament la de `Config.gs`. Es distingeixen majúscules i minúscules, i un espai de més també compta.
- **Diu «No s'ha pogut connectar».** No hi ha cobertura, o l'adreça està mal copiada. Ha d'acabar en `/exec`.
- **Diu «Actualitza l'script de Google per fer servir el calendari».** L'app demana el calendari, però l'script publicat és una versió antiga. Segueix els passos d'*Actualitzar l'script de Google*.
- **Diu «Falta autorizar el calendario»** (missatge de l'script, en castellà: falta autoritzar el calendari). A l'editor de l'script, tria `autorizar` al desplegable de funcions, prem *Executa* i accepta. Després publica una versió nova.
- **Diu «No encuentro el calendario»** (també de l'script: no troba el calendari). L'ID està mal copiat, o el calendari no està compartit amb el compte on hi ha el full.
- **L'app no s'actualitza.** Obre-la amb connexió i espera uns segons: es recarrega sola. Si no, tanca-la del tot (treu-la de les apps recents) i torna-la a obrir. També pots anar a *Ajustos* i tocar *Cercar actualitzacions*, al final de tot, al costat del número de versió.
- **A l'iPhone, l'enllaç de configuració s'obre a Safari i no a l'app.** És normal. Copia l'enllaç i enganxa'l a *Ajustos → Configuració* dins de l'app instal·lada.

## Actualitzar l'script de Google
L'app s'actualitza sola, però l'script del full no. Només cal fer-ho quan una versió nova ho digui a la [llista de canvis](../../commits/main) o quan l'app t'avisi.

1. Al full: *Extensions → Apps Script*.
2. Obre `Codi.gs`, esborra'n tot el contingut i enganxa-hi el nou [`Code.gs`](https://raw.githubusercontent.com/outsidestructure787/buho/main/apps-script/Code.gs). Desa. No toquis `Config.gs`: hi ha la teva clau.
3. *Implementa → Gestiona les implementacions*. Prem el llapis, a *Versió* tria *Versió nova* i prem *Implementa*.

L'adreça `/exec` continua sent la mateixa, així que als mòbils no cal canviar res. Si la versió nova afegeix columnes al full, apareixen soles a la sincronització següent.

## Preguntes freqüents
**Què passa si no hi ha cobertura?** Apuntes igual. A dalt es veu quants registres falten per enviar, i s'envien sols quan torna el senyal.

**I si dues persones apunten alhora sense connexió?** Quan torna el senyal, s'ajunten els registres de totes dues. Si totes dues editen el mateix registre, es queda l'última edició.

**És segur?** El full és privat i és al teu compte de Google. L'script només respon si rep la clau correcta. Qui tingui l'enllaç de configuració (o l'adreça i la clau) pot llegir i escriure al registre, i veure els esdeveniments del calendari que deixi passar el filtre, així que comparteix-lo només amb qui hagi d'apuntar.

**On es desen les dades?** Al mòbil i, si actives la sincronització, al teu full de Google. Si fas servir Búho sense sincronitzar i esborres les dades del navegador o canvies de mòbil, es perden. En aquest cas, exporta el CSV de tant en tant des d'*Ajustos → Exportar CSV*.

**Costa alguna cosa?** No. GitHub Pages, Google Sheets, Apps Script i Google Calendar són gratuïts per a aquest ús.

## Fer servir la teva pròpia còpia
Si prefereixes tenir la teva pròpia versió de l'app, fes un *fork* d'aquest repositori i activa *Settings → Pages → Deploy from a branch → main / (root)*. Són fitxers estàtics, sense compilació ni dependències: `index.html`, `i18n.js`, `sw.js`, `manifest.webmanifest` i `icons/`. Per afegir un idioma a l'app, copia un bloc d'`i18n.js`.

## Sobre el projecte
Seré pare aviat i buscava una app per apuntar les preses, el son i els bolquers que s'ajustés al que necessitem a casa: que funcioni sense cobertura, que la puguem fer servir tots dos des de mòbils diferents i que les dades siguin nostres. En vaig provar unes quantes i cap no em servia, així que vaig decidir fer-me'n una a mida.

No soc programador. Búho l'he fet amb l'ajuda d'una IA ([Claude](https://claude.ai)), així que demano disculpes per endavant als desenvolupadors professionals per ficar-me al seu terreny. Si veieu alguna cosa mal feta o que es pot millorar, obriu una [issue](../../issues). Us ho agrairé, i segur que aprendré alguna cosa.

---

<p align="center"><sub>Llicència MIT · vegeu <a href="LICENSE">LICENSE</a></sub></p>
