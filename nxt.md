# NXT Museum Amsterdam

NXT is het eerste museum in Nederland dat zich volledig richt op mediakunst. Bij NXT kan je digitale kunstinstallaties bekijken die volgens hen jouw blik verruimen en de zintuigen op scherp stellen. De kunst van morgen, vandaag.

Ik heb NXT museum bezocht op 15 Mei 2023. Tijdens het bezoek aan NXT hadden we de volgende opdracht: Kies je 1 installatie, dan wel tentoonstelling waarbij je een verslag maakt hoe je dit technisch zou kunnen namaken in de context van het Web. Het mag vrij abstract, en je hoeft niet in staat te zijn om het ook al direct na te maken, maar we willen vooral dat je nadenkt over hoe je op architectuur niveau zoiets kan bewerkstelligen. Probeer ook eens te kijken of je de kennis van de afgelopen 6 vakken kan toepassen om de installatie uit te breiden, te verreiken of toegankelijker te maken.

## Keuze installatie

Ik heb gekozen voor de installatie die je ziet in de eerste kamer dat je binnenkomt. Deze installatie laat op een lint van LED lampjes het beeld van een camera zien. Je ziet dus jezelf op linten van LED-lampjes. De installatie heet: [Enter](https://nxtmuseum.com/nl/artist/enter-ksawery-kirklewski/). De installatie is gemaakt door [Ksawery Kirklewski](https://ksawerykomputery.pl/works/). De installatie is simpel gezegd een digitale spiegel.

### Hoe zou ik dit technisch kunnen namaken in de context van het Web?

Ik heb tijdens de vorige weekly nerds sessies geleerd over [Three.js](https://threejs.org). Met Three.js kan je 3D omgevingen maken met WebGL. Three.js heeft ontzettend veel voorbeelden en een van deze voorbeelden maakt gebruik van kinect. Kinect is een infrarood camera die dieptemap kan maken van het beeld dat hij ziet, deze dieptemap kan dan worden uitgelezen en hiermee kan diepte worden bepaald. Three.js heeft hier dus al een voorbeeld mee gemaakt. Dit voorbeeld kan ik gebruiken om een soortgelijke installatie te maken als de installatie die ik heb gezien in NXT museum. Er is echter wel een kinect camera nodig om de video te kunnen tonen. Naast dit idee ben ik op een artikel gekomen via een klasgenoot. [Dit artikel](https://tympanus.net/codrops/2019/09/06/how-to-create-a-webcam-audio-visualizer-with-three-js/) legt uit hoe je ook met Three.js een webcam Audio visualizer zou kunnen maken. Ik zal beide voorbeelden uitleggen en een uiteindelijk een van de twee voorbeelden uitwerken hoe ik dit project zou aanpakken.

#### Kinect voorbeeld

[Het kinect voorbeeld](https://threejs.org/examples/#webgl_video_kinect) maakt dus gebruik van een kinect camera. De dieptemap van een kinect camera wordt uiteindelijk in een 3D omgeving geplaatst. Deze omgeving is interactief op basis van de positie van de muis.

Een voorbeeld van een kinect dieptemap is dit:

https://threejs.org/examples/textures/kinect.webm

Three.js kan dus volgens het voorbeeld dit omzetten in een 3D omgeving. Dit is een voorbeeld van hoe dit eruit ziet:

`Three.js_example.mp4`

#### Webcam Audio visualizer

[Het webcam audio visualizer voorbeeld](https://tympanus.net/codrops/2019/09/06/how-to-create-a-webcam-audio-visualizer-with-three-js/) maakt gebruik van de webcam van de gebruiker. De webcam wordt gebruikt om een audio visualizer te maken. Het beeld van de webcam wordt opgedeeld in allemaal punten, deze punten bewegen op basis van de audio. Dit ziet er als volgt uit:

`Three.js_webcam_audio_visualizer.mp4`

## Mijn keuze

Als ik een van beide voorbeelden zal uitwerken, dan zou ik kiezen voor het voorbeeld van de <b>webcam audio visualizer</b>. Van beide voorbeelden werkt dit idee met elke camera, er is dus niet perse een kinect camera voor nodig. Daarnaast is dit voorbeeld heel goed gedocumenteerd.

## Hoe zou ik dit project aanpakken?

Stel dat ik dit project zou gaan uitwerken, dan zou ik het volgende stappen ondernemen:

- Design maken van het interface en de eerste schermen schetsen.
- Opzetten van een Vite project met React.
- Opzetten van de HTML en CSS.
- Opzetten van de Three.js omgeving.
- Project afmaken.

### Design maken van het interface en de eerste schermen schetsen

Ik zou beginnen met het maken van een schets van alle schermen. Dit in de vorm van een Lo-Fi wireframe. Vervolgens zou ik elk scherm nog een keer uitwerken, maar dan in de vorm van een Hi-Fi wireframe in Figma. Dit zou ik doen om een idee te krijgen van hoe het eruit zou komen te zien. Als ik dit heb uitgewerkt dan krijg ik een idee van hoe ik de HTML en CSS zou moeten opzetten. Om dit zeker te weten zou ik nog een breakdown schets maken waarin ik de basis structuur van de HTML, CSS en JS uitwerk. Bij het schetsen van het design is het belangrijk om rekening te houden met de verschillende display mogelijkheden, omdat dit mogelijk een <em>kunstwerk</em> zou kunnen worden. Ik zou dus rekening moeten houden met de volgende display mogelijkheden:

- Desktop
- Tablet
- Mobile
- Tentoonstelling (projectie op een muur)

### Opzetten van een Vite project met React

Ik zou dit project uitwerken met Vite en React. Ik heb Vite leren kennen tijdens deze minor en ik ben tot zover een groot fan. Vite is een ontzettend snelle bundler en ik zou het graag willen gebruiken voor dit project. Daarnaast zou ik React gebruiken omdat ik hiermee al bekend, maar hier graag nog beter in zou willen worden.

Ik zou beginnen met het opzetten van een Vite project met React. Ik zou hiervoor de volgende commando gebruiken:

```zsh
npm create vite@latest
```

Vervolgens zou ik de volgende opties kiezen:

```zsh
project name: WebCamAudioVisualizer
project template: react
```

Als ik dit heb gedaan dan zou ik de volgende commando uitvoeren:

```zsh
cd nxt-museum
npm install
npm install three
```

Omdat ik zelf ook Scss wil gebruiken moet ik het volgende commando uitvoeren:

```zsh
npm add -D sass
```

Nu kan ik de site met vite starten met het commando

```zsh
npm run dev
```

### Opzetten van de HTML en CSS

Nu ik de basis heb opgezet kan ik beginnen met het opzetten van de HTML en CSS. Ik zou beginnen met het opzetten van de HTML. Ik zou beginnen met het opzetten van de basis structuur van de HTML. Omdat ik met Vite zou gaan werken staat het grootste gedeelte van het initialiseren van de HTML er al dus ga ik mij richten op het instellen van de overige meta tags en het opzetten van de component structuur.

```mermaid
flowchart LR
    A((Route)) --> ?{{Import}} --> B[Component]
    B --> E[JSX]
    B --> F[SCSS stylesheets]
    B --> G(NPM modules)
```

Vervolgens zou ik de demo uitwerken en het project afronden.

---

## Bronnen

- [NXT Museum](https://nxtmuseum.com/nl)
- [Artikel over Webcam Audio visualizer](https://tympanus.net/codrops/2019/09/06/how-to-create-a-webcam-audio-visualizer-with-three-js/)
- [Kinect Dieptemap](https://threejs.org/examples/textures/kinect.webm)
- [Site van de schermopname Webcam Audio visualizer](https://tympanus.net/Tutorials/webcam-audio-visualizer/index2.html)
