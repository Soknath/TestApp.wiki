I assume you already have a basic understanding of html. However please take a look at [W3School](https://www.w3schools.com/html/default.asp) for a basic understanding of it and others programming languages. 

### Step 1 
Create a simple html file 

```html
<!DOCTYPE html>
<html>
<head>
   <title>Page Title</title>
</head>
<body>

   <h1>My First Heading</h1>
   <p>My first paragraph.</p>

</body>
</html>
```



### Step 2
Import necessary CSS files and Javascript files normally inside head tag
```
...
<head>
   <link rel="stylesheet" href="https://unpkg.com/leaflet@1.0.3/dist/leaflet.css" />
   <script src="https://unpkg.com/leaflet@1.0.3/dist/leaflet.js"></script>
</head>
...
```
### Step 3
Write map container with div tag: this will later be referred to place more controls.
```
...
<body>
  <div id = "map"><div>
</body>
...
```
### Step 4
Adding necessary javascript to visualize the map

Finally It is ready to be visualized on browser and display your current location on map
```javascript
...
<body>
<script>
   var map = L.map('map').fitWorld();
   L.tileLayer('https://api.tiles.mapbox.com/v4/{id}/{z}/{x}/{y}.png?access_token=pk.eyJ1IjoibWFwYm94IiwiYSI6ImNpejY4NXVycTA2emYycXBndHRqcmZ3N3gifQ.rJcFIG214AriISLbB6B5aw', {
		maxZoom: 18,
		attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors, ' +
			'<a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>, ' +
			'Imagery © <a href="http://mapbox.com">Mapbox</a>',
		id: 'mapbox.streets'
	}).addTo(map);
</script>
</body>
```
The above sample code will tell the browser to display a map using map box street based map. 
Final product should look like this link [leaflet mobile](http://leafletjs.com/examples/mobile/example.html) 

### Step 5
Please find other useful tutorial at leaflet.js homepage to get better start.

Optional:
Please try to improve current html by make it responsive with different device sizes. To achieve this a local server is required such as [XAMPP](https://www.apachefriends.org/index.html). However I don't want to mixed up all the things here. This will include in the next few exercises.   