JSSRecipeCreator
================

This brief script allows one to rapidly make `.jss` recipes based on a set of template files. The recipes generated have (mostly) duplicated `INPUT` variables and JSSImporter arguments to further facilitate overriding the recipes. Since every organization structures their JSS differently, this allows a fair amount of sharing of recipes without needing to fork/copy/edit.

It has python-jss as a dependency, although if you're worried about making `.jss` recipes, you probably already have this. If not, grab it *with* the JSSImporter [here](https://www.github.com/jssimporter/JSSImporter), and make sure it's set up. It is used to grab existing category and computer group information.

You will need some template files to make this work. Defaults are provided in the `Templates` folder:
- **RecipeTemplate**: Allows you to specify values that are common to all of your recipes. JSSRecipeCreator will search the `Templates` directory for a file named `RecipeTemplate.xml` (this default can be changed in the preferences). If it is present, it will be used. If there is no `RecipeTemplate.xml`, JSSRecipeCreator will create a blank recipe XML structure to fill for you. For more info, see the Recipe Template section below. You can also run JSSRecipeCreator with the `-s` flag to force creating a recipe on the fly, or the `-r` option to specify a different recipe template than the default.
- **PolicyTemplate**: This is the `PolicyTemplate.xml` file you use with your JSSImporter recipes. The file doesn't actually need to be present, but if you copy it to the `Templates` directory , it will magically appear in the menu as an option, rather than having to key it in. Defaults to "Templates/PolicyTemplate.xml" (but you can change it in the preferences).
- **SmartGroupTemplates**: For each unique smart group you intend on using, you will need a SmartGroupTemplate (see the JSSImporter documentation for the structure of these). Again, it doesn't have to be present, but having it in the `Templates` directory will allow default-discovery and speed up your process. The preferences by default specifies 'SmartGroupTemplate.xml' as the default choice, which can of course be changed to suit your needs.





Advanced Recipe Creation
========================

See above for creating a package-only JSS recipe.

What do you do if you have a more annoying recipe? One that involves `exclusion_groups`, `extension attributes`, `scripts`, or perhaps a `pkg_id`?

At this point, get as far as you can with the automated creation and then hand-edit! Or add in handling to this project and send a pull-request. I would say that *most* JSS recipes can be processed with JSSRecipeCreator, and those few that are problems often require iterating through several test versions anyway.

Enjoy!
