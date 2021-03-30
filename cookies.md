# Localstorage & cookies

## Cookies

#### Wat zijn cookies?
Cookies zijn kleine bestandjes die een website op je computer, smartphone of tablet plaatst tijdens je bezoek aan de website.


#### Functionele cookies
Functionele cookies zijn noodzakelijk voor het goed werken van een website. Ze onthouden bijvoorbeeld je wachtwoord en je voorkeursinstellingen, zoals de taal waarin je de website wilt lezen. Ook onthouden ze welk artikel je in een webwinkel in een winkelmandje hebt geplaatst. En ze volgen hoe je door de website surft. Met deze informatie kan de website-eigenaar de werking van de website analyseren en verbeteren. Hij mag de gegevens niet gebruiken om bijvoorbeeld een profiel van het internetgebruik van jouw websitebezoeker op te stellen.


#### Analytische cookies
Analytische cookies meten websitebezoek, waarmee de eigenaar zijn website kan verbeteren. Denk aan het aantal bezoekers en de meest bezochte webpagina’s. Veel mensen gebruiken hiervoor Google Analytics.

Als de gegevens geanonimiseerd zijn, is de website-eigenaar niet verplicht een cookiemelding te plaatsen over analytische cookies. Wel moet hij in de privacyverklaring het gebruik van analytische cookies vermelden.


#### Tracking cookies
Tracking cookies volgen het bezoek aan de website om daarmee een profiel van websitebezoekers op te bouwen. Ze kunnen op basis daarvan de website optimaliseren of op jou afgestemde advertenties tonen. Tracking cookies zijn niet noodzakelijk voor het goed werken van een website.
 
De Telecomwet vereist dat de eigenaar van een website je om toestemming vraagt voor het plaatsen van deze zogenoemde tracking cookies. Er kan bijvoorbeeld een scherm of pop-up op je beeldscherm verschijnen met informatie over de cookies met de vraag om op akkoord te klikken. Of er staat dat je akkoord gaat zodra je gebruik gaat maken van de website. Je bent er vrij in wel of geen toestemming te geven. Verder moet het gebruik van tracking cookies in een privacyverklaring vermeld zijn.


#### Hoe kan je cookies uitzetten?

Firefox
 Ga naar de url about:preferences#privacy en schakel cookies uit

Google chrome

1. On your computer, open Chrome.
2. At the top right, click More  Settings.
3. Under "Privacy and security," click Site settings.
4. Click Cookies.
5. From here, you can:
    5.1 Turn on cookies: Next to "Blocked," turn on the switch.
    5.2 Turn off cookies: Turn off Allow sites to save and read cookie data.


#### Adblocker
Je kan een adblocker gebruiken om advertenties en tracking cookies in de webbrowser te blokkeren.


#### Wat gebeurd er als je cookies uitzet, terwijl je deze normaal aan had staan?

Als je cookies uitzet, terwijl je ze aan had, logt hij je overal uit. Je kan daarna ook bijna nergens meer inloggen.

#### Wat kan ik nog als ik cookies uitzet?

Websites die gebruik maken van een inlogsysteem, werken allemaal niet meer :(. Sites zoals GitHub &  waar je moet inloggen om de content te kunnen zien, moet je cookies voor aan zetten.

#### Wat gebeurd er als je cookies uitzet?
Inloggen bij heel veel websites kan niet meer. Sommige websites geven je een error message, en sommige websites geven helemaal niks mee. Ook niet dat het aan de cookies ligt.

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/github-login.png)

Cookies must be enabled to use github

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/codepen.png)

Codepen zwart scherm op het uitzetten van cookies

#### De cookiewet
Websites moeten bezoekers toestemming vragen voor plaatsing van cookies. De cookiewet maakt een uitzondering voor cookies die niet privacygevoelig zijn. Bijvoorbeeld voor cookies die bezoekersaantallen bijhouden.

Niet voor alle cookies is toestemming nodig. Voor cookies die geen of weinig inbreuk op de privacy maken, is geen toestemming van de bezoeker nodig. Dit zijn vaak cookies die een website beter laten werken.

#### Wat vind ik van de cookiewet?
Ik vind het een goed idee dat je gebruikers vraagt welke cookie gegevens ze wel en niet willen laten uitlezen. Zodat je als gebruiker precies weet wat er precies van jou getracked word en hoe ze hiermee omgaan.



## Localstorage

Met localStorage heb je toegang tot een Storage-object voor de oorsprong van het document; de opgeslagen gegevens worden opgeslagen in browsersessies. localStorage is vergelijkbaar met sessionStorage, behalve dat, hoewel gegevens die zijn opgeslagen in localStorage geen vervaldatum hebben, gegevens die zijn opgeslagen in sessionStorage worden gewist wanneer de pagina sessie eindigt.

Snelheid: toegang tot gegevens die zijn opgeslagen op lokale opslag is veel sneller dan het uploaden en downloaden van en naar de cloud.

Beveiligingsmaatregelen: u hebt volledige controle over hoe de gegevens worden opgeslagen, wie toegang heeft en informatiebeveiliging protocollen.


#### Hoe zet je Localstorage uit?

#### Firefox:

Ga naar de url: about:config en zoek naar dom.storage.enabled en zet deze value (boolean) naar false.

#### Chrome:

Ga naar de url: chrome://settings/content

C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --disable-local-storage --disable-session-storage


#### Internet Explorer

Ga naar internetopties en ga naar het kopje geavanceerd, ga naar beveiligen en schakel DOM-opslag inschakelen uit.


#### Microsoft edge

Select Settings → Advanced Settings → Cookies → Block all cookies


#### Is het voorspelbaar dat een gebruiker local storage uitzet?

Ik denk dat het niet voorspelbaar is als iemand zijn/haar localstorage wilt uitzetten omdat ik denk dat mensen soms niet weten wat het is tenzij je een techneut bent of als je er op wordt aangewezen. Het is soms lang zoeken als je het wilt uitzetten door de settings heen.


![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/null.png)

Localstorage is null

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/card-crash.png)

Applicatie werkt niet omdat de JS een error geeft


![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/card-work.png)


![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/young-crash.png)

Localstorage uit crash young voice

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/young-work.png)

Localstorage aan young voice

![codepen](https://raw.githubusercontent.com/wiki/RowinRuizendaal/browser-technologies-2021/img/nu.png)

Sommige afbeeldingen op nu.nl worden niet geladen met het uitzetten van localstorage
sessionStorage is null
window.localStorage is null
