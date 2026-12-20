# Visual Device Browser 4.8.2

[https://bitwigmods.com](https://bitwigmods.com)

[https://bitwigmods.gumroad.com](https://bitwigmods.gumroad.com)

[https://bitwigmods.com/#manuals](https://bitwigmods.com/#manuals)

## Versie 4.8

Settings → Mods → Visual Device Browser. Right mouse menu font size (px) geldt ook voor de categorie-submenu’s en staat op 16. Category editor font size (px) staat op 15. Beide zijn instelbaar van 12 tot 24. Kies onafhankelijk Right mouse menu font en Category editor font. De lijst bevat de lettertypen die Java op dit systeem kan vinden. Bij beperkte ruimte past de tekst zich aan. De vier instellingen gaan mee in een databaseback-up.

## Versie 4.7

De gratis versie ondersteunt nu 25 thumbnails tegelijk.

## Versie 4.6

De schuifgreep blijft actief wanneer thumbnails de lijsthoogte veranderen. Kies Settings → Mods → Visual Device Browser → Category button selection color → Open palette in browser. Sluit Settings, kies de achtergrondkleur voor geselecteerde knoppen en klik Apply. Default herstelt het gedrag van 4.5.

## Lettergrootte in 4.5

Settings → Mods → Visual Device Browser → Category button font size (px) bepaalt de tekstgrootte op de categorieknoppen (10–24 px, standaard 13 px). De knoppen schalen mee. Category label size (px) blijft apart voor de labels bij de ster.

## Kleurenpalet in 4.4

Open eerst de Visual Browser. Kies in Settings → Mods → Visual Device Browser bij de gewenste kleur Palette… → Open palette in browser. Sluit Settings. Het palet verschijnt in de zijbalk en bevat 256 kleuren. Zwart staat linksboven.

Klik op een kleur om het voorbeeld te bekijken. Links staat de opgeslagen kleur, rechts je keuze. Apply slaat de keuze op en sluit het palet. Cancel sluit zonder wijzigingen. Default selecteert de standaardkleur, bevestig met Apply. Met ‹ en › wissel je tussen de zeven instellingen. Bij wisselen vervalt een onbevestigde keuze.

De kleur van de transportcijfers vereist de bijpassende Minimal Dark-helper. Kies Default voor Theme default. Herstart via Patchbay om de wijziging in de transportbalk te zien.

## Categorieën in 4.3

Open Settings → Mods → Visual Device Browser. Use categories staat standaard aan.
De categorieën staan klaar. Je bepaalt zelf welke plug-in in welke categorie valt.

- Rechtsklik op een tegel of tekstregel. Beweeg over Add to FX category of Add to Device category. Klik op een naam om die toe te wijzen. Klik op de hoofdoptie als de muisaanwijzer bij beeldschaling het submenu niet opent. Herhaal dit voor iedere gewenste categorie. Klik op een aangevinkte naam om alleen die koppeling te verwijderen. Clear all categories wist alle koppelingen van deze plug-in.
- De goudkleurige knoppen onder het zoekgedeelte werken samen. Een vinkje betekent geselecteerd. Met Reverb en Delay zie je alle plug-ins uit een van beide categorieën. All wist het categoriefilter. De bestaande zoek-, type- en formaatfilters blijven van toepassing. Category buttons → Show all buttons (standaard) verdeelt de knoppen over meerdere rijen. Scrollable category buttons gebruikt ‹ en › om te bladeren. Bij te weinig hoogte schakelt de browser tijdelijk over op bladeren.
- Kies Manage categories → Open editor in browser. Sluit Settings en kijk in de actieve Visual Browser. De knop … in de categoriebalk opent dezelfde editor. Typ een naam in het zoekveld en klik + FX of + Device. Gebruik maximaal 32 tekens. Je kunt ook eerst een naam kopiëren en in Manage categories kiezen voor Add FX from clipboard of Add Device from clipboard.
- Met ↑ en ↓ verplaats je een categorie. Voor hernoemen typ je de nieuwe naam in het zoekveld en klik je naast de oude naam op Edit. Del gevolgd door Yes verwijdert een categorie en haar koppelingen. Plug-ins en afbeeldingen blijven behouden. Blader onderaan of met het muiswiel. Done sluit de editor.
- Group text list by category sorteert de tekstlijst in de ingestelde volgorde, met ongecategoriseerde plug-ins onderaan. Een plug-in met meerdere categorieën staat één keer in de lijst, bij de eerste categorie in de ingestelde volgorde. Name en Vendor bepalen dan de volgorde binnen een groep.
- Category button color en Category button font color bepalen de knopkleuren. Category label color en Category label size (px) gelden voor de labels bij de ster en de categoriekolom. De standaard is Gold, 12 px. De labels staan onder elkaar onder de ster. Elke categoriekleur heeft 256 opties, waaronder Black #000000.
- De namen, volgorde en koppelingen staan in %USERPROFILE%\Bitwig Thumbnails\categories.properties. Database → Export neemt ze mee. Import van een 4.2- of 4.3-back-up vervangt deze gegevens. Een oudere back-up zonder categorieën laat ze staan. Use categories uitzetten bewaart de gegevens.

Nieuw in 4.1 — Settings → Mods → Visual Device Browser. Tile top padding (px) 5, Image to name gap (px) 4, Name to vendor gap (px) 1. Bereik per instelling 0–60. De hoogte volgt het beeld en de naam. Bij meerdere kolommen bepaalt de hoogste tegel de rijhoogte. Tegel space (%) begrenst de afbeeldingshoogte.
Nieuw in 4.0 — Settings → Mods → Visual Device Browser → Bold thumbnail name en Bold vendor / format. Beide staan bij de eerste start uit. Een geïmporteerde oudere back-up kan de oude instelling voor de naam herstellen.
Nieuw in 3.8 — Settings → Mods → Visual Device Browser → Thumbnail name color (Gold) en Thumbnail vendor / format color (Dodger Blue). Paste en Load gebruiken hetzelfde groen. De Minimal Dark-helper van 3.7 blijft ongewijzigd.
Nieuw in 3.7 — VST2 | VST3 | CLAP | Paste | Load. Settings → Mods → Visual Device Browser → Transport digits color (Gold #FFD700). Vereist de bijpassende Minimal Dark dev.42 helper voor de kleuren. Herstart via Patchbay na een wijziging. Theme default herstelt de themakleur. Andere lichte tekst in de werkbalk kan meekleuren.
Settings → Mods → Visual Device Browser → Scroll handle width (px) bepaalt de breedte van de groene greep in beide weergaven. Kies 10 tot 48 pixels. De standaard is 24 pixels. De schuifkolom is 4 pixels breder.

## Right-click actions
Right-click a tile or a text row. Clear thumbnail deletes the assigned PNG
immediately. It leaves the plug-in, favorite and working status unchanged.
Not working shows a red cross and keeps the original PNG, which still counts
towards the free limit. Mark as working removes the cross. The marker does
not prevent loading. Status is local in Bitwig Thumbnails/not-working.txt.
Back this file up separately along with favorites.txt.
B toont uitsluitend ingebouwde Bitwig-devices. Groen is aan. Combineer met Devices, FX en de favorietenster. Standaard staat B uit.


## Favorites

Click the star at the top right of a tile or on a text row to mark or
unmark a favorite. A yellow star means on. The top star switches between
all matching items and favorites only. Devices, FX, format filters, search
and initial letters still apply. Right-click a tile for Add favorite,
Remove favorite or Refresh. You can also click Refresh in the status bar.

Favorieten blijven bewaard in %USERPROFILE%\Bitwig Thumbnails\favorites.txt.
Bewaar dit bestand apart bij een back-up. De bestaande database-export en
-import laten de favorieten ongemoeid. De filterster start uit.
## Free & licensed use

Gumroad activation enabled. Visit https://bitwigmods.com for purchase details.

Up to 25 assigned PNG thumbnails are free. Replacing one is free.
Trying a 26th thumbnail shows the licence screen without saving that image.
Back to free mode returns to the 25 thumbnails. If more than 25 are already
present, keep a backup and move surplus UUID-named PNGs to a separate
folder outside Bitwig Thumbnails, then click Check folder again.
The standard Bitwig browser remains available via the top bar.

Click https://bitwigmods.com for purchase details.
Copy the Gumroad licence key and click Paste license key on the licence
screen. Activation requires internet. Retry the 26th image after success.
See LICENSE.txt, PRIVACY.txt and THIRD_PARTY_NOTICES.txt.


VST2, VST3 en CLAP staan standaard aan. Schakel een formaat uit om het in alle weergaven te verbergen. Ingebouwde devices behouden hun eigen zichtbaarheid.

Settings → Mods → Visual Device Browser → Database. Kies Export en bewaar de ZIP op een veilige plek. Import opent een ZIP van deze versie en vraagt bevestiging. De mod controleert de inhoud en maakt eerst een reservekopie in %USERPROFILE%\Bitwig Thumbnails. De import vervangt de weergave-instellingen en gelijknamige thumbnails. Extra lokale thumbnails blijven behouden. Open het instellingenpaneel opnieuw als waarden nog niet zijn bijgewerkt.
De ZIP bevat alle gekoppelde PNG-bestanden en de 11 vaste weergave-instellingen. De plug-ins, Bitwigs eigen index, tijdelijke filters, log en next.png vallen erbuiten. De koppeling gebruikt Bitwigs interne sleutel. Als plug-ins op een andere pc een andere sleutel hebben, moet je hun afbeelding opnieuw koppelen.

Devices toont instrumenten. FX toont audio- en nooteffecten. Groen betekent ingeschakeld. Beide staan standaard aan en tonen samen ook items zonder type. Beide uit geeft een lege lijst. Thumbs wisselt tussen tegels en tekst. Refresh leest de lijst opnieuw met dezelfde filters.

Tegel space (%) onder Settings → Mods → Visual Device Browser regelt de hoogte van het afbeeldingsvak ten opzichte van versie 2.4. Kies 25% voor de compactste weergave, 50% voor de standaard of 100% voor de vorige indeling. Het vak blijft minimaal 76 pixels hoog. De afbeelding past zonder vervorming in het vak. De tekstlijst en lettergroottes blijven gelijk.

Onder Settings → Mods → Visual Device Browser stel je de fabrikantregel inclusief plug-informaat onder de tegel apart in met Vendor name font size (10–40, standaard 16) en Vendor name font type (standaard SansSerif, vet). De tekstlijst blijft ongewijzigd.

Klik eenmaal op een tegel of tekstregel om te selecteren. Dubbelklik om in te voegen op de geselecteerde track, of gebruik Load. Sleep met de linkermuisknop naar de gewenste track of een invoegplek in de device-keten. Laat los zodra Bitwig aangeeft dat het doel geschikt is. Een sleepactie start geen extra invoegverzoek. De log vermeldt de aanvraag, niet de uiteindelijke plaatsing door Bitwig.

Settings → Mods → Visual Device Browser bevat drie aparte opties voor de plug-innaam onder de afbeeldingen (Thumbs aan). Thumbnail font size loopt van 10 tot 40, standaard 18. Thumbnail font kiest het lettertype, standaard SansSerif. Bold thumbnail name en Bold vendor / format staan standaard uit. Lange namen krijgen maximaal twee regels. De lijst (Thumbs uit) en de fabrikantregel blijven onafhankelijk.

Typ boven de groene knop in het zoekveld. De lijst filtert op naam, fabrikant en formaat. Klik op Name of Vendor voor alfabetische sortering. Vendor sorteert per fabrikant en daarna per plug-innaam. Zonder fabrikant staan externe plug-ins onder Unknown. Onder Settings → Mods → Visual Device Browser bepaalt Thumbnails per row het vaste aantal kolommen (1, 2 of 3, standaard 1).

Kies Settings → Mods → Visual Device Browser. List font size (10–28, standaard 14), List font (standaard SansSerif) en Bold list text (standaard aan) gelden voor Thumbs uit. De rijhoogte schaalt mee. Bij een ontbrekend lettertype gebruikt Java een vervangend lettertype.

Experimenteel voor Bitwig Studio 6.1.10 Windows x64, Patchbay en Browser Framework 0.4.0-dev.1. Kies in Settings → Mods → Browser → Browser view de optie Visual Device Browser 4.8. De deviceweergave neemt de rechterzijbrowser over. Klik op de groene knop Visual Browser voor de normale filters, samples en presets. Het plusmenu blijft gelijk.

Klik op A–Z of 0–9 voor de beginletter van Name of Vendor. Nogmaals klikken heft het filter op. Typ in het zoekveld voor vrij zoeken. Thumbnail width (%) onder Settings → Mods → Visual Device Browser bepaalt de breedte per tegel (10–100%, standaard 70%). Hoge afbeeldingen passen binnen de beschikbare hoogte. Wis zoektekst met het kruisje in het zoekveld. Sleep de groene greep rechts omhoog of omlaag. De muis mag tijdens het slepen buiten de balk komen. Klik op de lege balk om te springen of gebruik het muiswiel.  De brede knop toont de actieve browser. Groen (Visual Browser) schakelt naar Bitwig, zwart (Bitwig Browser) boven het zoekveld schakelt terug naar Visual Browser.  Laat de instelling op Visual Device Browser 4.8 staan. Selecteer een tegel en klik Load om in te voegen op de geselecteerde track. Refresh leest de bestaande Bitwig-index opnieuw (maximaal 20.000 items).

Selecteer een tegel, maak met Win + Shift + S een uitsnede van alleen de plug-in en klik Paste. Paste leest een afbeelding. Paste license key leest tekst. De mod slaat de verkleinde afbeelding lokaal op in %USERPROFILE%\Bitwig Thumbnails. Paste of File vervangt de bestaande thumbnail bij succes. Bij een leeg klembord blijft deze behouden. Met Thumbs aan zie je het resultaat. Rechtsklik op een tegel of tekstregel en kies File... Het Windows-venster opent standaard in %USERPROFILE%\Bitwig Thumbnails. Kies een PNG, JPEG, BMP of GIF. WebP verschijnt alleen met een geïnstalleerde Java ImageIO-lezer voor WebP. Annuleren behoudt de bestaande thumbnail.

Test eerst in een leeg project. Bij problemen kies Standard of schakel de mod uit in Patchbay. Logbestand in %USERPROFILE%\Bitwig Thumbnails\VisualBrowser.log. Geen live test op Windows uitgevoerd.

Versie 4.8 gebruikt de kleurweergave van Bitwig. Bij een tekenexceptie vraagt de mod Browser Framework 0.4.0-dev.1 om de normale browser terug te zetten. Als dit mislukt of de weergave zwart blijft, kies Standard.

Klik op Thumbs om van weergave te wisselen. De zoekopdracht en selectie blijven behouden. De tekstlijst hoort bij de mod. De normale Bitwig-browser blijft beschikbaar via Standard.
