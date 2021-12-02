## Dag 4 (25-11)

### Chart component verbeteren

Vandaag kwam ik er achter dat ik liever een lijndiagram wilde maken dan een histogram. Ik heb de code voor het aanmaken van de rechthoeken dus aangepast naar code voor het plaatsen van cirkels. Hier kan ik helaas het codevoorbeeld niet van terugvinden.

### Context aanpassen naar nieuwe requirements.

Vandaag heb ik ook mijn `GeoJSONProvider` aangepast. Ik wist dat ik niet langer verschillende kaarten wilde gebruiken, maar alleen een kaart van de Nederlandse provincies. De code ziet er nu als volgt uit.

```javascript
import { useState, useEffect, createContext } from "react";
import fetchData from "../utils/fetchData";

const GeoJSONContext = createContext(null);

const url = ["https://cartomap.github.io/nl/wgs84/provincie_2021.geojson"];

export const GeoJSONProvider = ({ children }) => {
  const [provinceGeoJSONData, setProviceGeoJSONData] = useState(null);

  useEffect(() => {
    fetchData(url).then((d) => setProviceGeoJSONData(d));
  }, []);

  return (
    <GeoJSONContext.Provider value={provinceGeoJSONData}>
      {children}
    </GeoJSONContext.Provider>
  );
};

export default GeoJSONContext;
```

In mijn `Map` component kan de GeoJSON data nu op de volgende manier gebruikt worden.

```javascript
const geoJSONData = useContext(GeoJSONContext);

useEffect(() => {
  if (geoJSONData) {
    drawMap(geoJSONData, colorScale, subject, data);
  }
}, [geoJSONData]);
```

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-6) verder over mijn voortgang van dag 6.
