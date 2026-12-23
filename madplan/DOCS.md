# Madplan

## Kom i gang

1. Opret en konto på [tailscale.com](https://tailscale.com), og installér Tailscale-appen på telefonerne.
2. Slå **MagicDNS** og **HTTPS Certificates** til i Tailscales administration under *DNS*.
3. Start Madplan i Home Assistant, og åbn fanen **Log**.
4. Åbn linket til `login.tailscale.com` fra loggen, og godkend enheden "madplan".
5. Lidt efter står adressen i loggen: `https://madplan.<dit-netværk>.ts.net`. Den virker på alle enheder, hvor Tailscale er slået til.
6. Find "madplan" under *Machines* i Tailscales administration, og vælg **Disable key expiry**. Ellers skal du logge ind igen efter et halvt år.

Første gang adressen åbnes, kan det tage op til et minut, mens certifikatet hentes.

## Installér på telefonen

Åbn `https://`-adressen på telefonen.

- **iPhone (Safari):** Del-knappen → *Føj til hjemmeskærm*.
- **Android (Chrome):** menuen ⋮ → *Installér app* eller *Føj til startskærm*.

Åbn appen én gang med forbindelse. Derefter kan ugen, indkøbslisten og ugens opskrifter bruges uden forbindelse.

## Uden Tailscale

På hjemmenettet kan appen altid åbnes på `http://<Home Assistants adresse>:8080`. Appen har intet login, så alle på hjemmenettet kan bruge den. Porten kan slås fra under *Netværk* i indstillingerne. Åbn aldrig porten i routeren.

## Flyt en eksisterende database ind

1. Læg databasen i appens egen mappe med navnet `import.db`. Mappen ligger under `addon_configs` (eller `app_configs`) og ender på `_madplan`. Brug fx appen *Samba share*.
2. Genstart Madplan.
3. Loggen skriver "Databasen fra import.db er taget i brug".

Den tidligere database gemmes i samme mappe som `madplan-gammel-<tidspunkt>.db`.

## Backup

Databasen er med i Home Assistants backup. Appen stoppes et øjeblik, mens der tages backup.

## Hvis noget driller

- **Adressen virker ikke på telefonen:** tjek, at Tailscale er slået til på telefonen, og at den er logget på samme netværk.
- **Loggen beder om at slå HTTPS til:** åbn linket i loggen, eller slå *HTTPS Certificates* til i Tailscales administration.
- **"Kunne ikke forbinde til Tailscale" med en nøgle:** nøglen er udløbet eller brugt. Slet den i indstillingerne, genstart, og brug linket i loggen.
