## Dag 7 (30-11)

### MapLegend component

Om de data uit mijn kaarten inzichtelijker te maken wilde ik graag een legenda aan de kaarten toevoegen. Hiervoor heb ik het `MapLegend` component aangemaakt. Dit component bestaan simpelweg uit een `<svg>` element met daarin een groep voor de x-as.

```javascript
<svg ref={ref} className="MapLegend">
  <g className="x-axis"></g>
</svg>
```

#### X-as

Ik heb er voor gekozen om een horizontale legenda aan te maken. Een x-as was dus vereist. Deze heb ik met de volgende code waar gemaakt.

```javascript
const x = d3
  .scaleLinear()
  .domain([min, max])
  .range([0, legendWidth - 2 * padding]);

svg
  .select(".x-axis")
  .attr("transform", `translate(${padding}, ${legendHeight - padding})`)
  .call(
    d3
      .axisBottom(x)
      .tickFormat((d) => `${d}°`)
      .ticks(ticks)
      .tickSizeOuter(0)
  );
```

Met behulp van de aangegeven parameters bij het initialiseren van het component wordt er een schaal voor de x-as aangemaakt. Deze schaal wordt vervolgens gebruikt bij het tekenen van de as. In dit geval werkt de legenda alleen met numerieke data. Ook wordt er momenteel van uit gegaan dat de legenda temperaturen bevat. Dit zou makkelijk dynamischer gemaakt kunnen worden door in de `tickFormat()` methode een variabele te gebruiken.

#### Gradient aanmaken

Langs de x-as wilde ik graag een kleurverloop plaatsen om de legenda inzichtelijk te maken. Dit heb ik gedaan met behulp van een `<LinearGradient>` element.

```javascript
let defs = svg.append("defs");
let gradient = defs.append("linearGradient").attr("id", gradientId);

gradient.append("stop").attr("offset", "0").style("stop-color", "white");
gradient.append("stop").attr("offset", "1").style("stop-color", color);

svg
  .append("rect")
  .attr("transform", `translate(${padding}, ${padding})`)
  .attr("fill", `url(#${gradientId})`)
  .attr("width", legendWidth - 2 * padding + 1)
  .attr("height", legendHeight - 2 * padding);
```

Dit element moest worden opgeslagen in een `<defs>` element. Dit element wordt gebruikt om grafische elementen in op te slaan zonder ze direct te renderen. Vervolgens kan er met een referentie naar dit element gebruik van gemaakt worden. Het `<LinearGradient>` bestaat vervolgens weer uit twee `<stop>` elementen. Deze elementen bevatten de benodigde informatie voor het aanmaken van het kleurverloop, namelijk waar welke kleur moet beginnen, überhaupt welke kleuren er gebruikt moeten worden en in welke richting het kleurverloop getekend moet worden. Met behulp van het `<LinearGradient>` element kan er vervolgens een rechthoek aan de legenda toe worden gevoegd.

### Herbruikbaar maken

Het initialiseren van het `MapLegend` component ziet er als volgt uit.

```javascipt
<MapLegend min={15} max={45} color="red" gradientId="maxTemp" />
```

Door deze waardes aan te passen wordt de legenda dynamisch weergegeven. Zoals ik al eerder vermelde zou het niet al te lastig zijn om dit element nog dynamischer te maken. Dit zou behaald kunnen worden door al de contante waardes uit het component bij het initialiseren door te geven.

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-8) verder over mijn voortgang van dag 8.
