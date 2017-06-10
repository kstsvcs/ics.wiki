#### [Top](#top)ics covered
[Purpose](#purpose)   
[Categories](#categories)   
[Recipes](#recipes)   
--[Upload a Recipe](#upload-a-recipe)   
--[Edit a Recipe](#edit-a-recipe)   
--[Print a Recipe](#print-a-recipe)   
--[Delete a Recipe](#delete-a-recipe)   
[Items](#items)   
[Menu Management](#menu-management)   
--[Meal](#meal)   
--[Individual Category](#individual-category)  
--[Consumption](#consumption)   
--[IndividualCategory MealCount](#individualcategory-mealcount)   
--[Menu Chart](#menu-chart)
***
## [Purpose](#purpose)
Take care of what, when, how and how much to cook.   
    <div align="right"> [Top&uarr;](#top) </div>
***
## [Categories](#categories) 
* A recipe can belong to one or many categories. A category can have multiple recipes.
* CRUD of categories can be done through recipe/categoryGridList page reachable by clicking on the Recipe Management tab -> CategoryList link in the menu bar
* Category Color codes list can be viewed on the page item/listCategoryColorCodes reachable by clicking 'Category ColorCodes' link on the menu bar on the 'Create Category ColorCode' page.
* Color codes can be assigned to categories through the page item/createCategoryColorCode reachable by clicking the link 'New ColorCode' on the menu bar on the 'Category ColorCodes List' page.   
    <div align="right"> [Top&uarr;](#top) </div>
***
## [Recipes](#recipes)
Takes care of how to cook!
### [Upload a Recipe](#upload-a-recipe)
One or multiple recipes can be uploaded through csv file via the Recipe List page reachable by clicking on the Recipe Management tab -> RecipeList link in the menu bar.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Edit a Recipe](#edit-a-recipe)
Recipe can be edited by clicking on the Edit button on the menu bar of the showRecipeGrid page reachable by clicking on a recipe name in the grid on the Recipe List page reachable by clicking on the Recipe Management tab -> RecipeList link in the menu bar.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Print a Recipe](#print-a-recipe)
A recipe can be printed by 
* Selecting a recipe from the grid and clicking on the Print link at the bottom of the grid on the Recipe List page reachable by clicking on the Recipe Management tab -> RecipeList link in the menu bar.
* Clicking on the PRINT button at the bottom of the showRecipeGrid page reachable by clicking on a recipe name in the grid on the Recipe List page reachable by clicking on the Recipe Management tab -> RecipeList link in the menu bar.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Delete a Recipe](#delete-a-recipe)
Recipe can be deleted by clicking on the Delete link on the menu bar of the edit page mentioned in the '[Edit a Recipe](#edit-a-recipe)' section.   
    <div align="right"> [Top&uarr;](#top) </div>
***
## [Items](#items)
CRUD of items can be done through item/index page reachable by clicking on 'Item Management' tab.   
    <div align="right"> [Top&uarr;](#top) </div>
***
## [Menu Management](#menu-management)
### [Meal](#meal)
Takes care of when to cook.   
Various meals are served in the temple at different times of the day - for ex. breakfast, lunch, dinner etc. 
* CRUD of meals can be done through the meal/list page reachable by clicking on the 'Menu Management' tab -> Meal link on the menu bar of menuChart/menuChartGrid page.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Individual Category](#individual-category)
Category of individuals having meals in the temple. 
* CRUD can be performed through the individualCategory/list page which is reachable by clicking 'Menu Management' tab -> 'IndividualCategory' link on the menu bar of menuChart/menuChartGrid page. 
* Schedule of the meals for individual categories can be added/modified by clicking on the 'Meal Schedule' button at the bottom of the grid of the above (individualCategory/list) page.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Consumption](#consumption)
Refers to the consumption of a particular item (for ex. khichadi) by an individual categroy. For ex., how much of khichadi is consumed by a bramhachari. Contributes towards deciding how much to cook.
* Consumption is to be specified for each recipe. It can be added through the Consumption grid on the recipe/recipe page while editing a recipe as given in the '[Edit a Recipe](#edit-a-recipe)' section.
* Consumption for individual categories can also be uploaded as a csv file through the same page.   
    <div align="right"> [Top&uarr;](#top) </div>
### [IndividualCategory MealCount](#individualcategory-mealcount)
Contributes towards deciding how much to cook when.
* Meal date, individual category, meal and number of persons for each individual category can be CRUD from the individualCategoryMealCount/list page reachable from 'Menu Management' tab -> 'MealCount' link on the menu bar of menuChart/menuChartGrid page.   
    <div align="right"> [Top&uarr;](#top) </div>
### [Menu Chart](#menu-chart)
Takes care of what to cook on a particular date.
