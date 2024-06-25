in this documentation. you will learn how to modify maps.

this example assumes you already have the map initalized as superDiamondMap

`superDiamondMap.changeAttributes({`  
 `"style": "hybrid", //set view style to hybrid`  
 `"zoomlvl": "1" //set zoom level to 1`  
`});`  

as you can see in this example. we change the attributes of superDiamondMap. style to hybrid. zoomlvl to 1. 

This feature is not reccomended to be used. as the map will require a reload and when reloading the map will reset the view location.  
only use this when the map is not shown to user yet or the page load needs it.