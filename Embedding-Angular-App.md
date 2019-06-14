The app can be accessed directly from the cdn here:

https://cdn.zevross.com/nrdc/extreme-heat-county-map/v2/#/map

But to embed within another site, follow these steps

# Steps to embed
1. In the head section, the following snippets need to be included:
```
<!-- the href value (currently blank) needs to match the part of the url after the domain, whatever that is -->
  <base href="">

 <!-- angular material icons font -->
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">

  <!-- project styles (substitute v1 with whatever version is desired -->
  <link href="https://cdn.zevross.com/nrdc/extreme-heat-county-map/v2/styles.bundle.css" rel="stylesheet"/>
```
The links are to css, but the `<base href="">` will need to modified to match the url the page is being served at. If the url is "https://www.nrdc.org/issues/climate-change" then the href will need to be "/issues/climate-change/". Any part of the url after the domain name must be included here, so angular knows where to start appending in-app routing. 

2. In the `<body>` section of the page, include this single html element where you want the app div to show up:
```
 <!-- the only html element needed -->
  <nrdc-choropleth-heat-map>Loading...</nrdc-choropleth-heat-map>
```
3. Finally, at the end of the `<body></body>` section (inside of it at the end), include the following scripts:
```
 <script type="text/javascript" src="https://cdn.zevross.com/nrdc/extreme-heat-county-map/v2/inline.bundle.js"></script>
 <script type="text/javascript" src="https://cdn.zevross.com/nrdc/extreme-heat-county-map/v2/polyfills.bundle.js"></script>
 <script type="text/javascript" src="https://cdn.zevross.com/nrdc/extreme-heat-county-map/v2/main.bundle.js"></script>
```
4. The file names all match the cdn reference page, so the code can be copied/compared from there as well. 