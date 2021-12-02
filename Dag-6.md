## Dag 6 (29-11)

### Data toevoegen aan Map component

Vandaag ben ik aan de slag gegaan met het dynamisch weergeven van data in mijn kaarten. Hiervoor heb ik een kleurenschaal aangemaakt.

```javascript
const color = d3
  .scaleLinear()
  .domain([colorScale.minScaleValue, colorScale.maxScaleValue])
  .range(["white", colorScale.color]);
```

Deze kleurenschaal wordt dynamisch aangemaakt met behulp van het `colorScale` object. Het `colorScale` object bevat drie waardes, namelijk de minimale en maximale waardes van de schaal en de eindkleur. Deze waardes worden bij het initialiseren van het component doorgegeven.

```javascript
<Map
  colorScale={{ color: "blue", minScaleValue: 0, maxScaleValue: -30 }}
  subject="min"
  data={minProvinceTemp}
/>
```

Zoals hier te zien is wordt er bij het initialiseren van het component ook data meegegeven. Deze data wordt vervolgens gebruikt bij het inkleuren van de kaart.

```javascript
d3.select(`#${subject}`)
  .append("g")
  .selectAll("path")
  .data(geoJSONData.features)
  .enter()
  .append("path")
  .attr("d", path)
  .style("fill", (d) => color(data[d.properties.statnaam]));
```

### Herbruikbaar maken

Zolang de data overeenkomt met de data uit mijn voorbeeld kan deze kaart oneindig hergebruikt worden. De kaart kan door het `colorScale` object aan te passen ook visueel dynamisch worden weergegeven. Ook kan dit object met andere nederlandse GeoJSON objecten gebruikt worden. Wederom moet de data dan wel overeenkomen met mijn voorbeeld.

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-7) verder over mijn voortgang van dag 7.
