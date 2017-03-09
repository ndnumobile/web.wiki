Welcome to the web wiki!

NDNUMobile/Web Project

The main goal of this project was to create a map of the Notre Dame de Namur University at Belmont, California for prospective students and university workers, and such map shall feature icons leading to location descriptions, a list of locations with buttons leading to locations on the university, use of Mapbox to limit the university area covered to certain limits, links to university documents, zoom feature, searching bar. This map would greatly enlighten students and visitors about the locations and features of the university and improve maneuverability. 

List of Project Files:
* MapTest4.html- file containing the basic structure of the NDNU map website in HTML Code.
* MapTest.css- file containing the color structures and layouts in CSS code for the mapTest4.html file.
* AutoComplete.css- css stylesheet for the auto-complete feature in the searchBar.
* Default.css- css stylesheet for setting the structure of the header, footer and modal.
* MapBox.js- Javascript file containing the functions for finding locations after pressing a button or the searching function is contained which gives you location after typing it in the search bar. Json variable containing the many locations and their respective details is also included.
* CustomIcons- a directory containing icon images for each location.
* Require.js- javascript file containing functions for managing modules. Related to AutoComplete.
* ModalFunctions.js- javascript file containing functions for closing modals on reset or closing windows. Closes the welcoming modal if the user chooses so, welcome modal is displayed if the person clicks on welcome button.

List of Featured Locations
1. 1. Academic Success Center
1. 2. Administration
1. 3. Bookstore
1. 4. Business Office
1. 5. Cafeteria
1. 6. Campus Center
1. 7. Career Services
1. 8. Center for Spirituality
1. 9. Counseling and Health Services
1. 10. Cunningham Chapel Annex
1. 11. Civilly Hall
1. 12. Dean of Students/Student Affairs
1. 13. Financial Aid
1. 14. Gavin Hall
1. 15. Housing
1. 16. Human Resources
1. 17. International Student Office
1. 18. Julie Billiard Hall
1. 19. Koret Athletic Field
1. 20. Library Lawn
1. 21. Madison Art Center
1. 22. New Hall
1. 23. Office of Diversity
1. 24. Ralston Hall Mansion
1. 25. Registrar
1. 26. Sister Dorothy Stang Center
1. 27. Saint Joseph Hall
1. 28. Saint Mary's Hall
1. 29. Student Life and Leadership Office
1. 30. Tabard Inn
1. 31. Tube Center
1. 32. The Apartments
1. 33. The Carl and Celia Berta Gellert Library
1. 34. The Quad
1. 35. Toso Residence (Compiegne)
1. 36. Walter Gleason Gym
1. 37. Weigand Gallery
1. 38. Writing Center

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