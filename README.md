# 🚗 Det linjära garaget – CSS Flexbox

## Projektbeskrivning

Detta projekt är en praktisk övning i CSS Flexbox. Ett responsivt parkeringsgarage är skapat där åtta bilar organiseras i parkeringsrutor med hjälp av Flexbox.

Övningen demonstrerar hur element placeras, centreras och automatiskt fördelas över flera rader beroende på tillgängligt utrymme.

## Syfte och lärandemål

- Förstå flex containers och flex items.
- Organisera element längs huvudaxeln och tväraxeln.
- Använda `flex-wrap` för automatisk radbrytning.
- Skapa jämna mellanrum med `gap`.
- Centrera innehåll vågrätt och lodrätt.
- Använda nästlad Flexbox (Nested Flexbox).

## Teknologier

- **HTML5** – sidans struktur och innehåll.
- **CSS3** – layout, färger och utseende.
- **CSS Flexbox** – placering och centrering av element.

Projektet kräver inga externa bibliotek eller JavaScript.

## Projektstruktur

```text
FlexboxGarage/
├── index.html
├── garage-flex.css
└── README.md
```

## Uppgiftens krav

| Krav                             | Implementering                                      |
| -------------------------------- | --------------------------------------------------- |
| Maximalt 800 px brett garage     | `max-width: 800px`                                  |
| Centrerat garage                 | `margin: 0 auto`                                    |
| Parkeringsrutor bredvid varandra | `display: flex` och `flex-direction: row`           |
| Automatisk radbrytning           | `flex-wrap: wrap`                                   |
| Jämna mellanrum                  | `gap: 12px`                                         |
| Centrerade bilar                 | `justify-content: center` och `align-items: center` |

## Implementation

### HTML-struktur

Garaget består av en yttre container, ett garagegolv och åtta parkeringsplatser. Varje parkeringsplats innehåller en bil som representeras av en emoji.

```html
<div class="garage-container">
  <h1>Flexbox Parkeringsgarage</h1>
  <div class="garage-floor">
    <div class="parking-spot">
      <span class="car red">🚗</span>
    </div>
    <!-- Ytterligare sju parkeringsplatser -->
  </div>
</div>
```

### Centrering av garaget

```css
.garage-container {
  max-width: 800px;
  margin: 0 auto;
}
```

Garaget begränsas till 800 pixlars bredd och centreras horisontellt med automatiska sidomarginaler.

### Yttre Flexbox – organisering av parkeringsplatser

```css
.garage-floor {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
}
```

`display: flex` gör garagegolvet till en flex container. Parkeringsplatserna blir flex items och placeras vågrätt. När utrymmet inte räcker till skapar `flex-wrap: wrap` automatiskt en ny rad. `justify-content: center` centrerar rutorna på respektive rad.

### Inre Flexbox – centrering av bilar

```css
.parking-spot {
  width: 160px;
  height: 80px;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Varje parkeringsplats fungerar även som en egen flex container. Bilen centreras längs huvudaxeln med `justify-content` och längs tväraxeln med `align-items`.

Detta kallas **Nested Flexbox**, eftersom en flex container innehåller andra flex containers.

### Visuell design

Garaget har en mörk bakgrund, blå rubrik, streckade orange parkeringslinjer och bilemojis. Parkeringsrutorna är 160 × 80 pixlar och mellanrummet är 12 pixlar. `box-sizing: border-box` gör att kantlinjer och padding räknas in i angivna bredder och höjder.

## Responsiv layout

Vid maximal garagebredd får fyra bilar plats per rad. När webbläsarfönstret blir smalare minskar antalet parkeringsplatser per rad automatiskt genom Flexbox.

Layouten kräver inga media queries för själva radbrytningen. För bättre stöd på mobila enheter kan följande läggas till i HTML-filens `head`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

## Starta projektet

1. Placera `övning1.html` och `garage-flex.css` i samma mapp.
2. Öppna `övning1.html` i en webbläsare.
3. Ändra webbläsarfönstrets bredd för att testa den responsiva layouten.

Ingen installation eller webbserver krävs.

## Förväntat resultat

Vid maximal bredd visas åtta bilar fördelade på två rader med fyra parkeringsplatser per rad. Varje bil är centrerad i sin parkeringsruta.

## Testning

Följande kan kontrolleras manuellt i webbläsaren:

- [ ] Garaget är centrerat och maximalt 800 px brett.
- [ ] Fyra parkeringsplatser visas per rad vid maximal bredd.
- [ ] Parkeringsplatserna flyttas till nya rader när fönstret blir smalare.
- [ ] Mellanrummen är jämna.
- [ ] Samtliga bilar är centrerade i sina rutor.

## Möjliga vidareutvecklingar

- Lägga till numrering av parkeringsplatser.
- Visa lediga och upptagna parkeringsplatser med olika färger.
- Lägga till hover-effekter och CSS-animationer.
- Förbättra layouten för mycket små mobilskärmar.
- Jämföra lösningen med en motsvarande implementation i CSS Grid.

## Referenser

- [MDN – CSS Flexible Box Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN – Basic concepts of Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)

## Slutsats

Projektet visar hur CSS Flexbox kan användas för att skapa en flexibel, responsiv och lättunderhållen layout. Genom att kombinera yttre och inre Flexbox kan både parkeringsplatsernas placering och bilarnas centrering hanteras utan JavaScript.
