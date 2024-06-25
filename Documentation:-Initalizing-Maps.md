here we will learn to initalize maps

here we will show an example:
`var mapOptions = {`  
    `latitude: '56.662672018280674', // latitude: int. the latitude of the map start.`  
    `longitude: '23.740352462529007', // longtitude: int. the longtitude of the map start.`  
    `zoomlvl: '15', // Zoom level: 1-19. the level of the zoom`  
    `view: 'road', // View: 'road', 'aerial', 'hybrid'. the view of the map`  
    `width: '800',` // Width: 0+. The width of the map element.`  
    `height: '600', // Width: 0+. The height of the map element.`  
    `language: 'en', // Language: "??". any language code like "en"`  
    `containerId: 'bing-map' // ContainerID: HTMLElemId. id of the container of the map (create a container for map only. or you may experience deleted content)`  
`};`  
  
`var superDiamondMap = new SuperDiamondMap(mapOptions);`  

as you can see. the config shows multiple options with explenations of what they do.