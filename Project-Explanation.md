Welcome to the mobileappproject wiki!

Page1 Module:
The Page1 module defines a single component Page1Page which represents the page component for the "Picture of the Day" feature of the app.
The module imports and declares CommonModule, IonicModule, and Page1RoutingModule.
Page1RoutingModule defines a single route for Page1Page which maps the URL '/page1' to the Page1Page component.
Page1Page component displays the Astronomy Picture of the Day, obtained by calling the getAstronomyPicture() method of NasaApiService which makes a GET request to the https://api.nasa.gov/planetary/apod endpoint.
The page displays the image and an explanation.

Page2 Module:
The Page2 module defines a single component Page2Page which represents the page component for the "Mars Rover Photos" feature of the app.
The module imports and declares CommonModule, IonicModule, and Page2RoutingModule.
Page2RoutingModule defines a single route for Page2Page which maps the URL '/page2' to the Page2Page component.
Page2Page component displays the latest Mars Rover photos, obtained by calling the getLatestMarsRoverPhotos() method of NasaApiService which makes a GET request to the https://api.nasa.gov/mars-photos/api/v1/rovers/perseverance/latest_photos endpoint.
The page displays a gallery of images that can be scrolled through using a button.(Though im not sure why its only displaying 2 images and why the images arent fully complete)

Page3 Module:
The Page3 module defines a single component Page3Page which represents the page component for the "Search Images" feature of the app.
The module imports and declares CommonModule, IonicModule, FormsModule, and Page3RoutingModule.
Page3RoutingModule defines a single route for Page3Page which maps the URL '/page3' to the Page3Page component.
Page3Page component displays a search bar and a grid of images that match the search query, obtained by calling the searchImages() method of NasaApiService which makes a GET request to the https://images-api.nasa.gov/search endpoint.
The page updates the grid of images when the user types in the search bar and hits enter or clicks the search button.