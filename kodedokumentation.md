🧩 Modulstruktur — Storefront App
⚙️ JavaScript-moduler

Applikationen er opdelt i modulære filer for klar ansvarsfordeling.
main.js fungerer som entrypoint og styrer rendering, navigation og visninger.
api.js håndterer data fra DummyJSON API og adskiller logik fra UI.
cart.js administrerer indkøbskurven, localStorage og totalberegning.
utils.js indeholder små hjælpefunktioner til formatering og filtrering.
components/-mappen rummer UI-dele som header, nav, products og footer, hvor hver komponent styrer sin egen del af DOM’en.

🎨 SCSS-struktur

SCSS er opdelt i tre lag for genbrug og vedligeholdelse.
_variables.scss definerer farver, spacing og typografi baseret på 10-30-60 farveprincippet i blåtoner.
_mixins.scss indeholder layouts som flex, grid og container for at sikre konsistens.
style.scss importerer alt og definerer globale layouts, responsive regler og komponent-styling.

🧠 Samspil mellem JS og SCSS

JavaScript skaber strukturen dynamisk, mens SCSS styrer visuel form.
Komponenterne kobler data og præsentation, hvor JS-moduler genererer DOM-elementer og SCSS definerer deres udseende og grid-layout.
Samarbejdet gør løsningen modulær, responsiv og let at udvide.