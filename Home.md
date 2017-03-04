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

Location Search Function
var locationSearch = new autoComplete({
            selector: '#advanced-demo',
            minChars: 0,
            source: function(term, suggest){
                term = term.toLowerCase();
                var choices = [['St. Mary\'s Hall'], ['Financial Aid'], ['Registrar'], ['Business Office'], ['Public Safety'], ['Cafeteria'], ['The Carl and Celia Berta Gellert Library'], ['Library Lawn'], ['Walter Gleason Gym'], ['Campus Center'], ['Academic Success Center'], ['Admissions'], ['International Student Office'], ['Student Life & Leadership Office'], ['The Quad'], ['Writing Center'], ['Cunningham Chapel Annex'], ['Center for Spirituality'], ['Julie Billiart Hall'], ['Dean of Students/Student Affairs'], ['Career Services'], ['St. Joseph Hall'], ['Housing'], ['The Apartments'], ['Koret Athletic Field'], ['Toso Residence (Compiegne)'], ['Human Resources'], ['Administration'], ['New Hall'], ['Counseling and Health Services'], ['Taube Center'], ['Theatre'], ['Ralston Hall'], ['Weigand Gallery'], ['Madison Art Center'], ['Cuvilly Hall'], ['Bookstore'], ['Gavin Hall'],['Province Center']];
                var suggestions = [];
                for (i=0;i<choices.length;i++)
                    if (~(choices[i][0]+' '+choices[i][1]).toLowerCase().indexOf(term)) suggestions.push(choices[i]);
                suggest(suggestions);
            },
            renderItem: function (item, search){
                search = search.replace(/[-\/\\^$*+?.()|[\]{}]/g, '\\$&amp;');
                var re = new RegExp("(" + search.split(' ').join('|') + ")", "gi");
                return '<div class="autocomplete-suggestion" data-langname="'+item[0]+'" data-lang="'+item[1]+'" data-  val="'+search+'">'+item[0].replace(re, "<b>$1</b>")+'</div>';
            },
            onSelect: function(e, term, item){
                console.log('Item "'+item.getAttribute('data-langname')+' ('+item.getAttribute('data-lang')+')" selected by '+  (e.type == 'keydown' ? 'pressing enter' : 'mouse click')+'.');
                document.getElementById('advanced-demo').value = item.getAttribute('data-langname');
            }
        });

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
