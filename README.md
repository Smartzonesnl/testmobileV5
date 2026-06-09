# SolarSetter

Dit is het werkende demo-systeem. Het opent direct in de demo, niet in een overzichtspagina.

## Wat zit erin

- `index.html` - opent meteen het demo-systeem (stuurt door naar de demo hieronder).
- `solarsetter-demo.html` - de kant van de installateur: landing, AI-gesprek via WhatsApp, het klantportaal (leads & afspraken), inloggen.
- `solarsetter-beheer.html` - de operator-console (jouw team): klanten, koppelingen op afstand, taken, team, scorebord, prospects.

Op de klant-login staat "Werk je bij SolarSetter? Log in", die opent het beheer; vanuit het beheer kun je terug naar de klant-login. **Houd `solarsetter-demo.html` en `solarsetter-beheer.html` altijd in dezelfde map.**

## Belangrijk: dit is de voorkant

Dit is een werkende front-end. Alle data is nu nog tijdelijk (nepdata in het geheugen) en verdwijnt bij verversen. Knoppen als "Verbinden", "Beheren" en "Wachtwoord vergeten" tonen de juiste flow, maar versturen nog niets echt. De echte werking komt met de achterkant (Supabase + de koppelingen), zie de roadmap onderaan.

## Live zetten op Vercel

1. Maak een gratis account op https://vercel.com.
2. Zet deze map in een GitHub-repository (of sleep de map rechtstreeks in Vercel via "Add New... -> Project -> deploy without Git").
3. Bij "Framework Preset" kies je **Other** (er is geen build-stap, het zijn statische bestanden).
4. Klik **Deploy**. Vercel serveert de bestanden zoals ze zijn; de hoofd-URL opent meteen de demo.

Geen build, geen instellingen nodig. Wil je later een eigen domein, dan koppel je dat in Vercel onder Project -> Settings -> Domains.

## Contactformulier echt e-mail laten versturen (snelste manier)

Het contactformulier onderaan de pagina (en `contact.html`) is voorbereid op echte e-mailbezorging via Web3Forms, dat werkt op een statische site zonder eigen achterkant:

1. Ga naar https://web3forms.com, vul het e-mailadres in waar je de berichten wilt ontvangen en kopieer je gratis **access key**.
2. Open `solarsetter-demo.html` en `contact.html`, zoek `const CONTACT_ACCESS_KEY='';` en plak je key tussen de quotes.
3. Klaar: vanaf dan komen ingevulde berichten echt in je mailbox. Zolang de key leeg is, toont het formulier alleen een bevestiging (handig voor de demo).

Wil je het later via je eigen achterkant (Supabase) laten lopen in plaats van Web3Forms, dan kan dat ook, zie de roadmap hieronder.

## Volgende stap: koppelen met Supabase (de achterkant)

De voorkant staat. Om er een echt systeem van te maken, koppelt een ontwikkelaar de achterkant. Aanbevolen volgorde:

1. **Supabase-project** aanmaken (database + auth). Vul de sleutels in `.env.example` in.
2. **Echte login en rollen** (admin / setter / klant) via Supabase Auth, server-side afgedwongen. Vervang de huidige cosmetische login.
3. **Database-tabellen**: klanten, teamleden, leads, afspraken, taken, koppeling-status. Zet **Row Level Security (RLS)** aan zodat iedereen alleen zijn eigen data ziet.
4. **Echte koppelingen**, met de sleutels server-side (Vercel Environment Variables), niet in de browser: WhatsApp Business API, Solvari/Trustoo/Bobex, Google Agenda, CRM, en een webhook/Zapier-ingang. Verifieer bij elke webhook de afzender.
5. **Facturatie** via Mollie of Stripe (gehoste betaalpagina), inclusief automatische herinnering bij mislukte incasso.
6. **Te regelen voor je live gaat**: lead-deduplicatie, een alarm als een koppeling uitvalt, back-ups, een end-to-end test met een pilotklant, en op de juridische kant een verwerkersovereenkomst (AVG) en algemene voorwaarden.

Vercel + Supabase is hiervoor een prima, veelgebruikte combinatie: Vercel host de app en de server-functies, Supabase levert database, auth en opslag.

## Vuistregel beveiliging

Alles wat geheim is, hoort op de server: de echte login/rollen en alle API-sleutels. De Supabase anon key mag publiek, maar alleen met RLS aan. Zo voorkom je dat iemand via de browser bij data of koppelingen kan.
