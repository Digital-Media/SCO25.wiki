> Building a game around public transport!
<img alt="Pasted image 20251217223529" src="https://github.com/user-attachments/assets/a4ad9f8e-d47e-4909-9aa5-334563c8bf5c" />

## Goals:
- Integrate Live Public Transport Information
	- This is primarily focused on Trains
	- Some parts may be inaccurate & can be assumed or server calculated
- Display movement & route planning on a map
- Work on both mobile/desktop
- Create a simple game that can be played alone or together

## Approach
To achieve the Goals set above, I decided to create a web application, because...
- there are tons of resources out there
- it works great on mobile/desktop & is easy to join via just a URL
- I am quite proficient with web dev, so this is the fastest way to develop for me!

Next, I got to picking my Stack of Technology. Some are picked out of personal experience, others out of trial & error.

| Technology                       | Notes                                                                                                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Solid Start                      | Meta framework, powering frontend/backend communication & routing.                                                                                                        |
| hafas-client                     | A client for the hafas API, which powers many railway providers such as ÖBB or Deutsche Bahn                                                                              |
| open free map                    | The map tile server of my choosing                                                                                                                                        |
| maplibre-gl                      | The wrapper that displays the map & makes geo interactions possible                                                                                                       |
| @maplibre/maplibre-gl-directions | A plugin of maplibre that adds routing. This simply manages API calls and takes a string encoded geometry from the api-response & draws it, so it can easily be replaced. |
| osrm-backend                     | A docker container that handles routing. Needs to be setup with geodata (e.g. from geofabrik) & a custom profile for the railways.                                        |
| maputnik                         | A tool to customize map designs, which is great for highlighting specific details and hiding unnecessary clutter.                                                         |
| turf                             | Library for calculating distances.                                                                                                                                        |
## Instructions
### Setting up the frontend
First create a project in your preferred JS environment. I'm using Solid Start with TypeScript and TailwindCSS, so this guide will be tailored towards that, but the steps should be reproduceable for any JS environment.
```cmd
# create the base project by following the cli setup
npm create solid
# Install the dependencies
npm install hafas-client maplibre-gl @turf/turf @maplibre/maplibre-gl-directions solid-toast
```

I've used the following versions: 
```json
{
	"@maplibre/maplibre-gl-directions": "^0.9.0",
	"@solidjs/start": "^1.1.0",
	"@turf/turf": "^7.3.1",
	"hafas-client": "^6.3.6",
	"maplibre-gl": "^5.11.0",
	"solid-js": "^1.9.5",
	"solid-toast": "^0.5.0",
	"vinxi": "^0.5.7"
}
```
### Setting up the backend
The backend will provide the routing for the trains and is managed via Docker. It can be easily installed by following the up to date [guide](https://github.com/project-osrm/osrm-backend/pkgs/container/osrm-backend) from Open Source Routing Machine. The `wget` installation did not succeed for me, so I manually downloaded the latest Austrian files from [Geofabrik](https://download.geofabrik.de/europe/austria.html). One could go beyond Austria, but due to storage size & API limitations I started out with just Austria.
<img alt="Pasted image 20251217223900" src="https://github.com/user-attachments/assets/89cb54b5-d8ee-4d55-a273-a76d1d2e1cf9" />

### Customizing the Map
The customization mainly happened in [maputnik](https://maplibre.org/maputnik/). Since I wanted to work with OpenFreeMap & Maplibre, I chose OSM OpenMapTiles as my starting style. From there I hid various features like mountains, forests, grass, road signs, etc and massively toned down the vibrance of various features like roads and highways, while enhancing others like railroads. This resulted in a cleaner map that leads the focus towards the important features: railroads, train stations and country borders. The resulting mapstyle can be exported as a singular JSON file and easily imported upon map creation.
```js
new maplibregl.Map({
	style: "/customStyle.json",
});
```
<img alt="Pasted image 20251217223622" src="https://github.com/user-attachments/assets/dfe550d5-4b5d-4999-9614-3454049e78c7" />

### Adding functionality
The game requires a start & end location, coin balance management, route selection and travel visualization. Start & end location are easily achieved via station IDs, there is even a search feature in the hafas API.
```js
await client.locations(locationName, { results: 2 });
```
The coin balance is another easy feature, that I mostly handled via SolidJS's Signals to sync the numeric variable to the UI.
#### Route Selection
Route Selection is a more complex topic and begins with checking for the available departures at the players location. The following code snippet takes a  `station: string | Station | Stop | Location` argument as well as a timeframe in minutes where departures will be checked. As this game focuses on trains, busses & trams are ignored.
```js
await client.departures(station, {
	duration: nextXMinutes,
	linesOfStops: true,
	subStops: true,
	products: {
		suburban: true,
		regional: true,
		bus: false,
		tram: false,
	},
});
```

#### Travel Visualization
 Once the user has selected a route, it needs to be visualized. An easy way to achieve that is through the `MapLibreGlDirections` API, which queries the OSRM backend and displays a Polygon line and waypoints for the travel.
 ```js
 const directions = new MapLibreGlDirections(map, {
	 api: "http://localhost:5000/route/v1",
	 profile: "driving",
	 bearings: true,
	 requestOptions: {
	     overview: "full",
	     steps: "true",
	 },
});

directions.setWaypoints([]); // To request a new route
directions.clear(); // To clear routing
 ```
 The waypoints can be acquired through various ways, but in my implementation, I used the trip ID from the departure board, to acquire detailed information about the trip.
 ```js
 // Acquire the trip details
 const data = await client.trip(tripId, {
	stopovers: true,
	remarks: false,
});
// Define the waypoints array to be filled below                           
const waypoints: [number, number][] = [];
let startPosFound = false;
// Loop over all the stops of the trip
for (let i = 0; i < data.trip.stopovers.length; i++) {
	const stopover = data.trip.stopovers[i];
	// only count actual stations
	if (!stopover.stop || !stopover.stop.location) {
		continue;
	}
	// only start counting at the player's station & ignore previous stations that the train has visited on the trip. 
	// As stations may vary slightly due to precise platform locations or related stations, we're testing by distance between player location & stop location. Checking within 500m leads to overall more accurate results.
	if (length([langLongFromStation(stopover.stop), langLongFromStation(playerStation)] <= 0.5) {
		startPosFound = true;
	}
	if (startPosFound) {
		// add the longitude/latitude as a nested array. 
		waypoints.push([
			stopover.stop.location.longitude || 0,
			stopover.stop.location.latitude || 0,
		]);
	}
}
// apply the waypoints
directions.setWaypoints(waypoints);

// Helper function to convert a stop location to langitude/longitude coordinates
function langLongFromStation(station: Station | Stop | Location): [number, number] {
	if (station.type === "location") {
	    const location = station as Location;
	    return [location.longitude || 0, location.latitude || 0];
	} else {
	    const stat = station as Station | Stop;
	    return [stat.location?.longitude || 0, stat.location?.latitude || 0];
	}
}
 ```
<img alt="Pasted image 20251217223754" src="https://github.com/user-attachments/assets/d4954a01-5e59-4f38-8407-2f6e10988235" />

#### Gameplay Elements
To gamify this experience, I introduced a travel cost of 1 coin per minute of travel for regional trains and 2 coins per minute for interregional or international trains.
```js
// stops is a filtered Array<StopOver> of the trip that only contains stops from the actual path the player travels
const startTime = new Date(stops[0]?.plannedDeparture || "");
const endTime = new Date(stops[stops.length - 1]?.plannedArrival || "");
const durationMinutes = Math.floor(
	(endTime.getTime() - startTime.getTime()) / 60000
);
const perMinuteRate =
	product === "national" ||
	product === "international" ||
	product === "interregional"
	    ? 2
	    : 1;
const cost = durationMinutes * perMinuteRate;
```
Coins are randomly earned whenever a new station is visited. Travelling further away from the goal is always free to avoid players getting stranded, but as soon as the players push forward, they have to pay per minute of transit.
A toast is shown whenever coins are gained and the distance to the end location is calculated and displayed at the top middle of the screen. If within 500m of the target station, a green text is shown, stating that the target has been reached!