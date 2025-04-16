#Web Vitals metrics

Een goede website voldoet onder andere aan de 'Web Vitals metrics'.

- loading performance: largest contentful paint (LPC)
- interactivity: interaction to next paint (INP)
- visual stability: cumulative layout shift.

Ik heb drie testen gedaan die naar de performance kijken, ik heb mijn oude [middelbare school](https://vechtstedecollege.nl/) onderzocht. 

# 1. Lighthouse test
<img width="1121" alt="Scherm­afbeelding 2025-04-16 om 09 46 58" src="https://github.com/user-attachments/assets/f5ea26c4-924f-4015-88bd-e9257cc9530e" />

Bevindingen over de problemen:
- Largest Contentful Paint element = meet hoelang het duurt voordat de content in de viewport is gerenderd. --> 4,390 ms
- Defer offscreen images Potential savings of 2,125 KiB = plaatjes die je niet in het scherm ziet die zorgen voor een trage pagina opstart. Hij adviseert om lazy loading hiervoor te gebruiken
- Reduce unused CSS - potential savings of 144 KiB = Ongebruikte css verwijderen.
- Eliminate render-blocking resources Potential savings of 270 ms = kritische JS inline gebruiken en alle niet kritische "defferen". De resources blokkeren namelijk de eerste pagina paint.
- Minimize main-thread work -> 4.0 s = veel tijd besteed aan het parsen en compilen en executen van JS.

Passed audits:
- Minify CSS = minder CSS kan de payload verminderen
- Minify JS = minder JS kan de payload verminderen
- Initial server response time was short Root document took 30 ms = De server reageer tijd was heel erg snel wat goed helpt voor de rest van de site die de server nodig heeft.
- Efficiently encode images = geoptimaliseerde img's die laden sneller en gebruiken minder data.

# 2. Verschil desktop en mobile

De desktop versie is maar 9 puntjes beter. Dat valt opzich mee, maar er zijn wel maar 2 rode puntjes op desktop en wel meer passed audits. Waaronder de render blocking issues op mobile. Dit komt omdat een PC veel meer geheugen heeft om dat makkelijk en snel in te laden. Hetzelfde met de offscreen img's

<img width="1129" alt="Scherm­afbeelding 2025-04-16 om 10 18 41" src="https://github.com/user-attachments/assets/63833546-3f03-4a10-8309-b569d4ce6ba6" />


# 3. Pagespeed Insights
Over het algemeen valt het mee, maar je ziet wel echt dat de desktop veel sneller is met laden.
<img width="1098" alt="Scherm­afbeelding 2025-04-16 om 10 23 30" src="https://github.com/user-attachments/assets/3af5e89a-0206-4e0a-9eb7-6fc3646b71aa" />
<img width="917" alt="Scherm­afbeelding 2025-04-16 om 10 26 05" src="https://github.com/user-attachments/assets/52156aa0-759c-4417-813a-a52a74e1365f" />
