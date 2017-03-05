Based on previous exercise, we expect to have an empty map which show an entire world. This exercise aims to improve current html view by adding a bit of javascript to perform simple search on map.

Tools required:
* [Typeahead](https://twitter.github.io/typeahead.js/) a tool for preforming search auto complete and suggestion search

Example on adding button onto map:
* [Custom button on leaflet](http://www.coffeegnome.net/control-button-leaflet/)   

# Step 1 
The following codes tell leaflet to add a custom button on to map at the "topleft" position. The onAdd option allows lealfet the ability to style the button, while "onclick" function is ready to take action.
   
```javascript
// http://www.coffeegnome.net/creating-contr…button-leaflet
var customControl =  L.Control.extend({

  options: {
    position: 'topleft'
  },

  onAdd: function (map) {
    var container = L.DomUtil.create('div', 'leaflet-bar leaflet-control leaflet-control-custom');

    container.style.backgroundColor = 'white';     
    container.style.backgroundImage = "url(http://t1.gstatic.com/images?q=tbn:ANd9GcR6FCUMW5bPn8C4PbKak2BJQQsmC-K9-mbYBeFZm1ZM2w2GRy40Ew)";
    container.style.backgroundSize = "30px 30px";
    container.style.width = '30px';
    container.style.height = '30px';

    container.onclick = function(){
      console.log('buttonClicked');
    }

    return container;
  }
});
var map;
var readyState = function(e){
  map = new L.Map('map').setView([48.935, 18.14], 14);
  L.tileLayer('http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png').addTo(map);
  map.addControl(new customControl());
}

window.addEventListener('DOMContentLoaded', readyState);
```
# Step 2
To change from button into search box. the following code has to be added into container
```javascript
container.innerHTML = '<form><input id = "the-basics" type="text" name="search" placeholder="Search.."></form>'
```
# Step 3
Remove others necessary style i.e. backgroundImage, width, ... and add autocomplet and suggestion into the box
```javascript
var substringMatcher = function(strs) {
  return function findMatches(q, cb) {
    var matches, substringRegex;

    // an array that will be populated with substring matches
    matches = [];

    // regex used to determine if a string contains the substring `q`
    substrRegex = new RegExp(q, 'i');

    // iterate through the pool of strings and for any string that
    // contains the substring `q`, add it to the `matches` array
    $.each(strs, function(i, str) {
      if (substrRegex.test(str)) {
        matches.push(str);
      }
    });

    cb(matches);
  };
};

var states = ['Alabama', 'Alaska', 'Arizona', 'Arkansas', 'California',
  'Colorado', 'Connecticut', 'Delaware', 'Florida', 'Georgia', 'Hawaii',
  'Idaho', 'Illinois', 'Indiana', 'Iowa', 'Kansas', 'Kentucky', 'Louisiana',
  'Maine', 'Maryland', 'Massachusetts', 'Michigan', 'Minnesota',
  'Mississippi', 'Missouri', 'Montana', 'Nebraska', 'Nevada', 'New Hampshire',
  'New Jersey', 'New Mexico', 'New York', 'North Carolina', 'North Dakota',
  'Ohio', 'Oklahoma', 'Oregon', 'Pennsylvania', 'Rhode Island',
  'South Carolina', 'South Dakota', 'Tennessee', 'Texas', 'Utah', 'Vermont',
  'Virginia', 'Washington', 'West Virginia', 'Wisconsin', 'Wyoming'
];

$('#the-basics .typeahead').typeahead({
  hint: true,
  highlight: true,
  minLength: 1
},
{
  name: 'states',
  source: substringMatcher(states)
});
```

You just have added a search functionality with predefined lists, such as good start we will comeback here again when we get to know more about data and make this search through our database.
* Please make sure that you have add the "typeahead.js" into header of html, otherwise you will get error when including this search functionality. 
```javascript
<script src="./js/typeahead.js"></script>
```
Finally, our map should look similar to [this](https://mapzen.com/documentation/search/images/geocoder-search-box.png)