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

Final product should look like this link [leaflet mobile](http://leafletjs.com/examples/mobile/example.html) 

### Step 5
Please find other useful tutorial at leaflet.js homepage to get better start.