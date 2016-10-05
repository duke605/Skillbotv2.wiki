### Recipe
#### Add
```
!recipe add [-n|--name=<name>] [-e|--exp=<exp>] [-l|--level=<level>] 
[-u|--units=<units>] [-s|--skill=<skill>] [-E|--extra=<extra>]
[-i|--input=<input...>] [-o|--output=<output...>]

== Description ==
Adds a recipe that can be used by people looking for training methods.

== Example ==
!recipe add -n="Decorated cooking urn (nr)" -e=130 -l=81 -s=Crafting
-u=630 -i="Soft clay:2" -o="Decorated cooking urn (nr)"

The above command would add a recipe called "Decorated cooking urn (nr)"
that renders 130 experience, requires level 81 Crafting, and needs 2 
soft clay to produce one Decorated cooking urn (nr)"

== Options ==
`-n, --name REQUIRED STRING
The name of the recipe, Usually named after the output or the input if 
there is no output.`

-e, --exp REQUIRED DOUBLE [exp >= 1]
The amount of experience given by completing the recipe once.

-l, --level REQUIRED INT [level >= 1 && level <= 120]
The level needed to do the recipe.

-s, --skill REQUIRED SKILL [Woodcutting, Firemaking, Cooking, Construction, 
Crafting, Prayer, Summoning, Magic, Herblore, Mining, Smithing, Fishing, 
Fletching, Runecrafting, Farming, Hunter]
The skill the recipe is for.

-E, --extra OPTIONAL INT
Any extra cost the recipe might have from items that are not tradable but 
buyable from a shop like cleansing crystals.

-i, --input OPTIONAL 
A list of inputs for the recipe if there are any. 
Format: \<itemName|itemId\>:\<quantity\>

-o, --output OPTIONAL LIST<STRING>
A list of outputs for the recipe if there are any. 
Format \<itemName|itemId\>:\<quantity\>
```
#### Remove
```
!recipe remove <recipeId|"latest">

== Description ==
Removes a recipe.

== Example ==
!recipe remove latest

The above command would remove the latest recipe made by you.
```
#### Search
```
== Usage ==
!recipe search [-s|--skill=<skill>] [-L|--level] [-u|--username<username>] [-i|--image] [-p|--page=<page>] [-l|-limit=<limit>] [-o|--order]

== Description ==
Searches recipes for the given skill that you are able to do.

== Example ==
!recipe search -s=Woodcutting -u=duke605 -o=Fast cheap -l=120

The above command would list recipes for woodcutting that the user "duke605" could do at their current level and order the results by how fast they would get him to 120 and them by the cheapest methods.

== Options ==
-s, --skill REQUIRED SKILL
The skill you are looking for recipes for.

-L, --level REQUIRED INT [level >= 1 && level <= 120]
The level you wish to achieve in the given skill.

-u, --username REQUIRED STRING
Your in game name.

-i, --image OPTIONAL BOOL
Whether or not you want the results to output as an image or ASCII table. (Good for mobile users)

-p, --page OPTIONAL INT [page >= 1]
The page of results to show.

-l, --limit OPTIONAL INT [limit >= 1]
The amount of results you wish to be returned for 1 page. Changing this value wil change the number of pages there are.

-o, --order OPTIONAL ORDER... [Fast, Slow, Cheap, Expensive, Name, Level]
How the results will be ordered.
```