Welcome to the web wiki!

NDNUMobile/Web Project

Campus Guide Requirements

1. Campus Guide- Visitors should be presented with a map of the NDNU campus.
2. Initial Information Modal- Visitors should be able to zoom in on the campus map to view building level information, and zoom out to view the entire campus.
3. Campus Map- Visitors should be presented with a map of the NDNU campus.
4. Map Zoom- Visitors should be able to zoom in on the campus map to view building level information, and zoom out to view the entire campus.
5. Location Search- Allow searching of the NDNU campus for buiding locations, and points of interest.
6. Main catalog of locations- Maintain a respository of all NDNU buildings, key points of interest, along with all relevant meta-data (i.e. images, videos, audio files, descriptions, etc.)
7. Auto-complete search- Visitors should be presented with relevant search terms to resolve their partial entries.
8. Auto-suggest search- Visitors should be presented with relevant search locations as they type.
9. Building selection- Either thru search, or by selecting a location indicator on the map, a visitor should be presented with an image/video of the selected building, and pertinent information about the location.
10. Building details- While viewing a building, visitors should be able to identify key rooms and offices within that building.
11. Navigation (hamburger features)- Visitors should be able access a menu which offers manual selection of key locations, and various helpful resources.
12. Key locations- Visitors should be able to scroll through a static list of critical locations.
13. FAQs- Visitors should be able to find infromation regarding frequently asked questions (i.e. How to access and troubleshoot Wifi, How to gain access to the Gym, When are Chapel Services, etc.)
14. Documents- Visitors should be able to access PDF versions of common student documents (i.e. registration, add/drop, atriculation, etc.)

Catalog of Featured Locations
1. Academic Success Center
2. Administration
3. Bookstore
4. Business Office
5. Cafeteria
6. Campus Center
7. Career Services
8. Center for Spirituality
9. Counseling and Health Services
10. Cunningham Chapel Annex
11. Civilly Hall
12. Dean of Students/Student Affairs
13. Financial Aid
14. Gavin Hall
15. Housing
16. Human Resources
17. International Student Office
18. Julie Billiard Hall
19. Koret Athletic Field
20. Library Lawn
21. Madison Art Center
22. New Hall
23. Office of Diversity
24. Ralston Hall Mansion
25. Registrar
26. Sister Dorothy Stang Center
27. Saint Joseph Hall
28. Saint Mary's Hall
29. Student Life and Leadership Office
30. Tabard Inn
31. Tube Center
32. The Apartments
33. The Carl and Celia Berta Gellert Library
34. The Quad
35. Toso Residence (Compiegne)
36. Walter Gleason Gym
37. Weigand Gallery
38. Writing Center

Sample JSON function which describes a university location:
    {
                "type": "Feature",
                "properties": {
                    "title": "Cuvilly Hall",
                    "description": "Cuvilly Hall houses a minority of classrooms. It is located up the hill from Ralston Manor and the Weigand Gallery.",
                    "image": "https://www.youtube.com/embed/0oiWSImRNEw",
                    "history": "Named after a small village in Picardy, France, where St. Julie Billiart was Born in 1751.",
                    "video": "https://www.youtube.com/embed/wcF3hWxleFg",
                    "icon": "https://upload.wikimedia.org/wikipedia/commons/8/87/Google_Chrome_icon_(2011).png"
                },
                "geometry": {
                    "coordinates": [-122.287009,37.517927],
                    "type": "Point"
                }
            },

Sample function which leads to the location being marked on map:
function pressBtnCampus() {
        var z = document.getElementById('location5').innerHTML;

		if(z == "Campus Center")
		{
        	map.flyTo({center: [-122.284934,37.517124],speed: 0.3});
        	var popup = new mapboxgl.Popup({closeOnClick: true})
        	.setLngLat([-122.284934,37.517124])
        	.setHTML('<h3>Campus Center</h3><p>The Campus center is comprised of the Academic Success Center, Admissions Office, International Student Office, and Student Life and Leadership Office</p>')
        	.addTo(map);
        }
    }

An example of the CSS Code used to change the structure and features of the website:
#navbar-white.navbar-default .navbar-nav>li>ul>li>a:hover{
    color:#006699;
    background-color:gold; /*Hovering with gold color*/
}

List of files used to make the project:
map4Test.html
chicago-parks.geojson
ndnuLocations.geojson
customIcons
auto-complete.css
default.css
mapTest.css
auto-complete.js
auto-complete.min.js
locationSearch.js
mapbox.js
modalFunctions.js
require.js
session.js

How the website looks currently:
![My Unicorn](/Users/GregYakovlev3/Desktop/NDNUMapPicture.jpg).

New additions to the Json file with pictures and videos integrated.
{
                "type": "Feature",
                "properties": {
                    "title": "Cafeteria",
                    "description": "Our cafeteria provides a variety of meals and snacks prepared by Bon Appetit. There are vegetarian, vegan, and gluten-free options.",
                    "image": "./img/placeholder.gif",
                    "audio": "./audio/PinkNoise_15min.mp3",
                    "history": "Test test test",
                    "video": "https://www.youtube.com/embed/wcF3hWxleFg",
                    "icon": "./customIcons/forkAndKnife.svg",
                    "iconSize":[25,25]
                },
                "geometry": {
                    "coordinates": [-122.285235,37.517219],
                    "type": "Point"
                }
            }