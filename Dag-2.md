## Dag 2 (23-11)

### `GeoJSONDataProvider` component

Vandaag ben ik aan de slag gegaan met het toepassen van een context in mijn project. Ik wilde dit graag doen omdat ik meerdere dezelfde kaarten wilde tekenen. Ik wilde dus niet telkens per kaart een nieuwe `fetch()` uitvoeren. In plaats van Hiervoor heb ik het `GeoJSONDataProvider` component aangemaakt. Dit component laadt de benodigde GeoJSON data één maal in. Deze data kan vervolgens middels een context in andere componenten gebruiken.

Ik maak de context aan met behulp van de `createContext()` methode. Vervolgens gebruik ik een aantal `useState()` methodes om voor elk kaarttype een `fetch()` uit te voeren. De resultaten plaats ik vervolgens in de `value` van de context. Op deze manier ik het mogelijk om de data in de andere componenten te gebruiken.

```javascript
import { useState, useEffect, createContext } from "react";
import fetchData from "../../utils/fetchData";

const GeoJSONContext = createContext({
  province: null,
  township: null,
  tourism: null,
});

const urls = [
  "https://cartomap.github.io/nl/wgs84/provincie_2021.geojson",
  "https://cartomap.github.io/nl/wgs84/gemeente_2021.geojson",
  "https://cartomap.github.io/nl/wgs84/toeristengebied_2021.geojson",
];

export const GeoJSONProvider = ({ children }) => {
  const [provinceGeoJSONData, setProviceGeoJSONData] = useState(null);
  const [townshipGeoJSONData, setTownshipGeoJSONData] = useState(null);
  const [tourismGeoJSONData, setTourismGeoJSONData] = useState(null);

  useEffect(() => {
    fetchData(urls[0]).then((d) => setProviceGeoJSONData(d));
    fetchData(urls[1]).then((d) => setTownshipGeoJSONData(d));
    fetchData(urls[2]).then((d) => setTourismGeoJSONData(d));
  }, []);

  return (
    <GeoJSONContext.Provider
      value={{
        province: provinceGeoJSONData,
        township: townshipGeoJSONData,
        tourism: tourismGeoJSONData,
      }}
    >
      {children}
    </GeoJSONContext.Provider>
  );
};

export default GeoJSONContext;
```

### Fetch Data

Voor het ophalen van de GeoJSON data heb ik de `fetchData()` functie geschreven. Deze functie moet een url ontvangen als parameter. Met deze opgegeven url wordt vervolgens de benodigde `JSON` data opgehaald. Momenteel pas ik deze functie toe bij het ophalen van de GeoJSON data voor het tekenen van mijn kaarten.

```javascript
const fetchData = async (url) => {
  try {
    const response = await fetch(url);
    const data = await response.json();
    return data;
  } catch (error) {
    console.log(error);
  }
};

export default fetchData;
```

### Refactor van `App` en `Map` component

Het `GeoJSONDataProviver` component kan vervolgens in `App.js` toegepast worden. Zoals in de code hieronder te zien is wordt er gebruik gemaakt van het `geoJSONProvider` component in de return statement van de `App()` functie. Dit betekent dat al de kinderen van het `GeoJSONProvider` component toegang hebben tot de variabele uit de respectievelijke context.

```javascript
import Map from "./components/Map/Map";
import { GeoJSONProvider } from "./components/providers/GeoJSONProvider";
import "./App.css";

function App() {
  return (
    <div className="App">
      <GeoJSONProvider>
        <Map mapType="province" subject="province1" />
        <Map mapType="province" subject="province2" />
        <Map mapType="township" subject="township1" />
        <Map mapType="township" subject="township2" />
        <Map mapType="tourism" subject="tourism1" />
        <Map mapType="tourism" subject="tourism2" />
      </GeoJSONProvider>
    </div>
  );
}

export default App;
```

In de instanties van mijn `Map` component moet het nu dus mogelijk zijn om de GeoJSON data uit de context te gebruiken. De `geoJSONData` in mijn `Map` component wordt nu uit de context van het `GeoJSONProvider` component gehaald door de `useContext()` methode toe te passen.

```javascript
import React, { useContext, useEffect } from "react";
import * as d3 from "d3";
import GeoJSONContext from "../providers/GeoJSONProvider";
import "./Map.css";

const Map = ({ mapType, subject }) => {
  const geoJSONData = useContext(GeoJSONContext);

  useEffect(() => {
    if (geoJSONData[mapType]) {
      drawMap(subject, geoJSONData[mapType]);
    }
  }, [geoJSONData]);

  return (
    <div>
      <h1>{subject}</h1>
      <svg id={subject} className="Map"></svg>
    </div>
  );
};
```

Lees [hier](https://github.com/Steinberg99/frontend-applications/wiki/Dag-3) verder over mijn voortgang van dag 3.
