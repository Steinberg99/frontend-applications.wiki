## Dag 8 (1-12)

### Chart component

Mijn chart component bestaat uit een `<svg>` element met vijf groepen. Elk van deze groepen heeft zijn eigen taak en wordt gevuld met bepaalde content.

- In de `plot-area-background` groep wordt de achtergrond van de grafiek geplaatst. Het gaat in dit geval om de rechthoeken en lijnen die in de achtergrond van de grafiek zichtbaar zijn.
- In de `previous-plot-area` groep worden de punten en lijn van de data van de vorige eeuw geplaatst. Deze data wordt in het grijs weergegeven zodat er een makkelijk vergelijking gemaakt kan worden met de huidige eeuw.
- In de `plot-area` groep worden de punten en lijn van de huidige eeuw weergegeven.
- In de `x-axis` en `y-axis` worden respectievelijk de x-as en de y-as weergegeven.

```javascript
<svg ref={ref} className="Chart">
  <g className="plot-area-background"></g>
  <g className="previous-plot-area"></g>
  <g className="plot-area"></g>
  <g className="x-axis"></g>
  <g className="y-axis"></g>
</svg>
```

Deze groepen zijn geïmplementeerd in de volgorde waarin ze getekend moeten worden met de achtergrond als eerst en de assen als laatst. Op deze manier worden de assen boven alle andere groepen getekend.

![Chart](./images/chart.png)

#### X-as en y-as.

Voor het aanmaken van de assen maak ik gebruik van de volgende code.

```javascript
const x = d3
  .scaleBand()
  .domain(data.map((d) => d.month))
  .range([0, chartWidth - 2 * padding]);

const y = d3
  .scaleLinear()
  .domain([max, min])
  .range([0, chartHeight - 2 * padding]);

svg // Add the x axis to the chart.
  .select(".x-axis")
  .attr("transform", `translate(${padding}, ${chartHeight - padding})`)
  .call(d3.axisBottom(x).tickSizeOuter(0));

svg // Add the y axis to the chart.
  .select(".y-axis")
  .attr("transform", `translate(${padding}, ${padding})`)
  .call(
    d3
      .axisLeft(y)
      .tickFormat((d) => `${d}°`)
      .ticks(yAxisTickAmount)
  );
```

De benodigde data voor het aanmaken van deze assen staan momenteel als constanten aan de bovenkant van het component. Deze waarden zouden eventueel ook als parameters doorgegeven kunnen worden bij het aanmaken van het component. Op deze manier zou de grafiek nog dynamischer zijn dan dat hij al is.

#### Punten

Ik wilde graag met behulp van punten op mijn grafiek de gemiddelde maandtemperaturen weergeven. Hiervoor heb ik de volgende code geschreven.

```javascript
svg // Add the dots to the chart.
  .select(".plot-area")
  .attr("transform", `translate(${padding}, ${padding})`)
  .selectAll("circle")
  .data(data)
  .enter()
  .append("circle")
  .attr("class", "temp-dot")
  .attr("cx", (d) => x.bandwidth() / 2 + x(d.month))
  .attr("cy", (d) => y(d.temperature))
  .attr("r", radius);
```

Middels de `select()` methode selecteer ik eerst de `plot-area` groep. Hier voeg ik vervolgens met behulp van de data de punten aan de grafiek toe. De punten worden dynamisch gepositioneerd door gebruik te maken van de schalen van de x-as en y-as. Vervolgens wordt de radius van de cirkels bepaald. Met behulp van CSS worden de punten vervolgens ingekleurd.

#### Lijn tussen de punten

Om de stijging en daling van de temperatuur tussen de seizoenen weer te geven wilde ik graag een lijn tussen de punten tekenen. Hiervoor gebruik ik de volgende code.

```javascript
svg // Add the line to the chart.
  .select(".plot-area")
  .append("path")
  .datum(data)
  .attr("class", "temp-path")
  .attr("transform", `translate(${x.bandwidth() / 2}, 0)`)
  .attr(
    "d",
    d3
      .line()
      .x((d) => x(d.month))
      .y((d) => y(d.temperature))
  );
```

Wederom wordt de lijn toegevoegd aan de `plot-area` groep. De lijn wordt met behulp van een `<path>` element in één keer getekend. Bij het aanmaken van deze lijn wordt er ook gebruik gemaakt van de `datum()` methode in plaats van de `data()` methode. Dit was vereist omdat de lijn in één keer wordt getekend.

#### Hulplijnen langs de y-as

Om de grafiek leesbaarder te maken wilde ik hulplijnen langs de y-as plaatsen. Hiervoor heb ik de volgende code geschreven.

```javascript
svg
  .select(".plot-area-background")
  .attr("transform", `translate(1, ${padding})`)
  .selectAll("line")
  .data(y.ticks(min + step, max, step))
  .enter()
  .append("line")
  .attr("class", "background-line")
  .attr("x1", padding)
  .attr("x2", chartWidth - padding)
  .attr("y1", (d) => 0.5 + y(d))
  .attr("y2", (d) => 0.5 + y(d));
```

Deze lijnen worden toegevoegd aan de `plot-area-background` groep. Met behulp van de `ticks()` methode is mijn code in staat om een array aan te maken met de waarden die langs mijn y-as staan. Deze waarden gebruik ik vervolgens in mijn schaal van de y-as om een hulplijn te tekenen op de juiste hoogte. Bij het aanmaken van een lijn moeten er twee punten mee worden gegeven, vandaar dat de hoogte en breedte van de lijn tweemaal mee moeten worden gegeven. De lijn wordt vervolgens met behulp van CSS gestyled.

#### Achtergrond rechthoeken

Om de grafiek nog duidelijker te maken wilde ik graag rechthoeken aan de achtergrond toevoegen. Deze rechthoeken moesten om en om getekend worden tussen de waardes langs mijn y-as. Hiervoor heb ik de volgende code geschreven.

```javascript
svg // Draw the background rectangles of the chart.
  .select(".plot-area-background")
  .selectAll("rect")
  .data(
    y
      .ticks(min + step, max, step)
      .filter((d, i) => i % 2 === 0 && i !== yAxisTickAmount)
  )
  .enter()
  .append("rect")
  .attr("class", "background-rect")
  .attr("width", chartWidth - 2 * padding)
  .attr("height", backgroundRectHeight)
  .attr("x", padding)
  .attr("y", (d) => y(d));
```

Wederom maak ik hier gebruik van de `ticks()` methode om de waardes langs de y-as te achterhalen. Het aanmaken van de rechthoeken moet echter om en om gebeuren. Dit effect heb ik gecreëerd door de waarden te filteren op de index waarin ze in de array voorkomen. Als de index een oneven getal is wordt hij uit de array gefilterd. Ook de laatste waarde wordt uit de array gefilterd. De overgebleven array wordt vervolgens gebruikt voor het tekenen van de rechthoeken.

### Herbruikbaar maken

Dit component zou makkelijk nog dynamischer gemaakt kunnen worden door de constanten niet in het component zelf te plaatsen, maar als parameters mee te geven bij het initialiseren van het component.

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-9) verder over mijn voortgang van dag 9.
