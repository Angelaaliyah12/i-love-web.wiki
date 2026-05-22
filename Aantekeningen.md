
<img width="594" height="286" alt="image" src="https://github.com/user-attachments/assets/04029595-f208-49ee-be51-e30aaa47d8f4" />

## Performance-audit:

De Web Vitals metrics: Hiermee meet je de snelheid van websites
 De Core Web Vitals zijn de drie belangrijkste statistieken hiervoor
<img width="1187" height="321" alt="image" src="https://github.com/user-attachments/assets/a982f601-1414-4f99-88dc-76fa6ba33a48" /> <br>

Binnen FDND is Performance een van de vier principes waarmee we RAPPE websites maken:

Responsive
Accessibility
Performance
Progressively Enhanced

HTML en CSS worden via het Document Object Model (DOM) en het CSS Object Model (CSSOM) gecombineerd tot een render tree.Zodra de render tree bekend is, kan een browser pixels gaan tekenen.
Oftewel: hoe eerder de browser de DOM en de CSSOM heeft kunnen maken, des te sneller de site voelt.

# Wat zijn responsive images

- Responsive images helpen de browser om het beste plaatje te kiezen voor de eindgebruiker.
- We hebben hiervoor drie opties: srcset, picture in html en image-set in CSS (voor backgrounds).

## picture:
- <picture> is een HTML element waar we verschillende <source> elementen aan kunnen meegeven en een default, zodat we de browser op weg helpen met de juiste afbeelding te kiezen.

## image-set:
- We kunnen in CSS backgrounds ook responsive images gebruiken dmv image-set. Hier kun je een ook weer een lijstje aan formats meegeven, zodat de browser zelf kan kiezen welke het gebruikt.

## Srcset:
- We kunnen het srcset attribuut gebruiken in <img> en in <source> elementen. Hiermee kunnen we de browser vertellen dat we verschillende afbeeldingsformaten hebben, zodat die zelf de juiste keuze kan maken. In combinatie met het sizes attribuut kun je de browser ook op weg helpen met verschillende media queries. Dit wordt wel [snel ingewikkeld](https://cloudfour.com/thinks/responsive-images-the-simple-way/).
