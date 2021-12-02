## Dag 1 (22-11)

### React

Vandaag ben ik begonnen met het initialiseren van mijn React project. Dit heb ik gedaan door het volgende commando uit te voeren.

- `npx create-react-app frontend-applications`

Na het uitvoeren van dit commando had ik een basis React applicatie waar ik op kon voortborduren. Voor het aanmaken van componenten wilde ik ook graag de terminal gebruiken. Hiervoor heb ik het volgende commando gebruikt.

- `npx generate-react-cli component Map`

Het uitvoeren van dit commando heeft een `generate-react-cli.json` bestand aangemaakt. In dit bestand staat de regels opgeslagen waaraan nieuwe componenten in mijn project aan moeten voldoen. Deze regels moest ik eenmaal invullen na het uitvoeren van dit commando. Wanneer ik een component aanmaak wordt er automatisch een JavaScript en CSS bestand aangemaakt.

### `Map` component

Vorige week was ik aan de slag gegaan met het maken van kaarten. Dit wilde ik graag ook in in React kunnen doen. Hiervoor heb ik het `Map` component aangemaakt. Dit component is in staat om met een GeoJSON bestand een kaart te tekenen. Het component kan herbruikt worden om met verschillende GeoJSON bestanden verschillende kaarten te tekenen. De code van het component staat hieronder weergegeven.

```javascript
import React, { useState, useEffect } from "react";
import * as d3 from "d3";
import "./Map.css";

function Map(props) {
  const [geoJSONData, setGeoJSONData] = useState({});

  useEffect(() => {
    fetchGeoJSONData(props.geoJSONUrl);
  }, []);

  const fetchGeoJSONData = async () => {
    try {
      const response = await fetch(props.geoJSONUrl);
      const data = await response.json();
      setGeoJSONData(data);
    } catch (error) {
      console.log(error);
    }
  };

  drawMap(props.id, geoJSONData);

  return (
    <div>
      <h1>{props.id}</h1>
      <svg id={props.id} className="Map"></svg>
    </div>
  );
}

function drawMap(id, geoJSONData) {
  const width = 500;
  const height = 500;

  const projection = d3.geoMercator().fitSize([width, height], geoJSONData);
  const path = d3.geoPath(projection);

  d3.select(`#${id}`)
    .append("g")
    .selectAll("path")
    .data(geoJSONData.features)
    .enter()
    .append("path")
    .attr("d", path);
}

export default Map;
```

Door dit component te gebruiken in mijn applicatie ben ik in staat de volgende visualisaties te maken.

![kaarten](./images/kaarten.png)

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-2) verder over mijn voortgang van dag 2.
