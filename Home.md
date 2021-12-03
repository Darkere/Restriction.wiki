Welcome to the Restriction wiki!

Restriction allows you to restrict rightclick actions until certain conditions are met. Restrictions are defined in datapacks. 

Example datapack here: https://github.com/Darkere/Restriction/files/7651949/testdatapack.updated.zip


Possible types: "seesky", "level", "dimension", "height", "time", "gamestage", "and", "or"


Possible restricted objects: "mod", "tag", "item/block"


Each restriction can only use one of these. 


Usage: 


"mod": "minecraft",
"tag": "minecraft:beds",
"name": "minecraft:stone",


Each restriction may apply to block placement or item usage. Depending on the item you may need to activate both.


Usage: 


"item": true,
"block": true,


The dimension and gamestage restriction type have their own specifier:


"dimension": "minecraft:overworld",
"stage": "example_stage",


The "and" and "or" restriction types can be used to combine multiple restrictions. In that case the restricted object comes from the top level restriction. The sub restriction types may be defined in the "first" and "second" block (see example datapack). 
 

"amount" is hopefully self explanatory

"errorKey":"your.custom.lang.key" can be used to Output custom Error Messages.