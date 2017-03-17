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
* ModalFunctions.js- javascript file containing functions for closing modals on reset or closing windows. Closes the welcoming modal if the user chooses so, welcome modal is displayed if the person clicks on welcome button.
* AutoComplete.js- javascript file used for autocomplete function for the search Bar.
* locationSearch.js- javascript file used to complete searches with the advanced-demo selector.

List of Featured Locations
*    1. Academic Success Center
*    2. Administration
*    3. Bookstore
*    4. Business Office
*    5. Cafeteria
*    6. Campus Center
*    7. Career Services
*    8. Center for Spirituality
*    9. Counseling and Health Services
*    10. Cunningham Chapel Annex
*    11. Civilly Hall
*    12. Dean of Students/Student Affairs
*    13. Financial Aid
*    14. Gavin Hall
*    15. Housing
*    16. Human Resources
*    17. International Student Office
*    18. Julie Billiard Hall
*    19. Koret Athletic Field
*    20. Library Lawn
*    21. Madison Art Center
*    22. New Hall
*    23. Office of Diversity
*    24. Ralston Hall Mansion
*    25. Registrar
*    26. Sister Dorothy Stang Center
*    27. Saint Joseph Hall
*    28. Saint Mary's Hall
*    29. Student Life and Leadership Office
*    30. Tabard Inn
*    31. Tube Center
*    32. The Apartments
*    33. The Carl and Celia Berta Gellert Library
*    34. The Quad
*    35. Toso Residence (Compiegne)
*    36. Walter Gleason Gym
*    37. Weigand Gallery
*           38. Writing Center

Javascript function for the opening of the Welcoming Modal: 
`openWelcomeModal.onclick = function(){`
    `modalopen.innerHTML = '<div id="modalContent" class="modal-content2 autoModal ">'`

                `+'<div class="modal-header2 autoModal">'`
                    `+'<div class= "modal-image2"><img src="http://i.imgur.com/A35ss2e.png" alt="argo"></div>'`
                    `+'<div class="modal-title2">Welcome to the NDNU Campus Tour!</div>'`
                    `+'<span onClick="ribbonClose()" class="close2">&times;</span>'`
                `+'</div>'`

                `+'<div id="modalPrime" class="modal-body2 autoModal">'`
                    `+'<h4>This is an interactive map.</h4>'`
                    `+'<p><u>Helpful Hints</u></p>'`
                    `+'<p2><span class="glyphicon glyphicon-check"></span>  Use the search bar above to search for a location, or click on map locations for a popup description.<br> <span class="glyphicon glyphicon-check"></span> Use the navigation menu in the upper left corner to see a list of campus buildings, find printable school documents or browse FAQ\'s.<br><span class="glyphicon glyphicon-check"></span> To close a popup window: click the close button in the top right, or click anywhere on the map. </p2>'`
                `+'</div>'`
                `+'<div class="modal-footer2 autoModal">'`
                `+'</div>'`
            `+'</div>';`
    `modalopen.className = "modal2 autoModal";`
    `modalopen.style.display = "block";`

    `$("#wrapper").toggleClass("toggled");`
`}`

Sample JSON function which describes a university location:

`    {`
                `"type": "Feature",`
                `"properties": {`
                    `"title": "Cuvilly Hall",`
                    `"description": "Cuvilly Hall houses a minority of classrooms. It is located up the hill from Ralston Manor and the Weigand Gallery.",`
                    `"image": "https://www.youtube.com/embed/0oiWSImRNEw",`
                    `"history": "Named after a small village in Picardy, France, where St. Julie Billiart was Born in 1751.",`
                    `"video": "https://www.youtube.com/embed/wcF3hWxleFg",`
                    `"icon": "https://upload.wikimedia.org/wikipedia/commons/8/87/Google_Chrome_icon_(2011).png"`
                `},`
                `"geometry": {`
                    `"coordinates": [-122.287009,37.517927],`
                    `"type": "Point"`
                `}`
            `},`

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

`#navbar-white.navbar-default .navbar-nav>li>ul>li>a:hover{`
    `color:#006699;`
    `background-color:gold; /*Hovering with gold color*/`
`}`

New additions to the Json file with pictures and videos integrated.

`{`
                `"type": "Feature",`
                `"properties": {`
                    `"title": "Cafeteria",`
                    `"description": "Our cafeteria provides a variety of meals and snacks prepared by Bon Appetit. There are vegetarian, vegan, and gluten-free options.",`
                    `"image": "./img/placeholder.gif",`
                    `"audio": "./audio/PinkNoise_15min.mp3",`
                    `"history": "Test test test",`
                    `"video": "https://www.youtube.com/embed/wcF3hWxleFg",`
                    `"icon": "./customIcons/forkAndKnife.svg",`
                    `"iconSize":[25,25]`
                `},`
                `"geometry": {`
                    `"coordinates": [-122.285235,37.517219],`
                    `"type": "Point"`
                `}`
            `}`
