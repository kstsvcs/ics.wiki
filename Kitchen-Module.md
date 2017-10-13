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
----[Weekly View](#weekly-view)  
----[Add/Update Sheet](#addupdate-sheet)   
----[Reset Sheet](#reset-sheet)   
----[Add Blank Menu Charts](#add-blank-menu-charts)   
----[Print Menu Chart](#print-menu-chart)   
----[Total Items](#total-items)   
[Reports](#reports)   
--[Consumption Report](#consumption-report)   
--[Item Count Report](#item-count-report)
***
## [Purpose](#purpose)
Takes care of what, when, how and how much to cook.   
    <div align="right"> [Top&uarr;](#top) </div>
***
## [Categories](#categories) 
* A recipe can belong to one or many categories. A category can have multiple recipes.
* CRUD of categories can be done through recipe/categoryGridList page reachable by clicking on the Recipe Management tab -> CategoryList link in the menu bar
* Category Color codes list can be viewed on the page item/listCategoryColorCodes reachable by clicking 'Category ColorCodes' link on the menu bar on the 'Create Category ColorCode' page.
* Color codes can be assigned to categories through the page item/createCategoryColorCode reachable by clicking the link 'New ColorCode' on the menu bar on the 'Category ColorCodes List' page.   
    [Top&uarr;](#top)   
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
    [Top&uarr;](#top)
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
    [Top&uarr;](#top)
### [Individual Category](#individual-category)
Category of individuals having meals in the temple. 
* CRUD can be performed through the individualCategory/list page which is reachable by clicking 'Menu Management' tab -> 'IndividualCategory' link on the menu bar of menuChart/menuChartGrid page. 
* [Schedule](#schedule) of the meals for individual categories can be added/modified by clicking on the 'Meal Schedule' button at the bottom of the grid of the above (individualCategory/list) page.   
    [Top&uarr;](#top)
### [Consumption](#consumption)
Refers to the consumption of a particular item (for ex. khichadi) by an individual categroy. For ex., how much of khichadi is consumed by a bramhachari. Contributes towards deciding how much to cook.
* Consumption is to be specified for each recipe. It can be added through the Consumption grid on the recipe/recipe page while editing a recipe as given in the '[Edit a Recipe](#edit-a-recipe)' section.
* Consumption for individual categories can also be uploaded as a csv file through the same page.   
    [Top&uarr;](#top)
### [IndividualCategory MealCount](#individualcategory-mealcount)
Contributes towards deciding how much to cook when.
* Meal date, individual category, meal and number of persons for each individual category can be CRUD from the individualCategoryMealCount/list page reachable from 'Menu Management' tab -> 'MealCount' link on the menu bar of menuChart/menuChartGrid page.   
     [Top&uarr;](#top)
### [Menu Chart](#menu-chart)
Takes care of what to cook on a particular date. Menu Chart grid can be viewed on the menuChartGrid page which appears on clicking the 'Menu Management' tab.    
    [Top&uarr;](#top)
##### [Weekly View](#weekly-view)
* Menu Chart grid displays weekly view. The menu charts of a particular week can be viewed by clicking on the 'Date for Weekly View' button and specifying any date of the week in the dialog which appears.
* Menu charts for the current week can be viewed by clicking on the 'Current Week' button. Similarly, menu charts for next week and previous week of the current week can be viewed by clicking on the corresponding buttons.   
    [Top&uarr;](#top)
##### [Add/Update Sheet](#add/Update-sheet)
* MenuChart can be added by clicking on the 'Add/Update Sheet' link at the bottom of the grid on the menuChartGrid page which appears on clicking the 'Menu Management' tab. On the 'Add/Update Sheet' dialog, enter the date, event, ekadashi, and the items for the meals. Click on Save button. Menu chart for the date specified will be added. It will be highlighted with a yellow background color if it is ekadashi. 
* Freehand cooking: In case if the user wants to add a recipe on the fly, he can click on the 'Freehand Cooking' button and add the recipe. This recipe can then be used to populate the menu chart sheet.
* Default extra items: Create a menu chart with the date 11-11-1111. All the items addded to this menu chart sheet are the default extra items for all sheets.   
    [Top&uarr;](#top)
##### [Reset Sheet](#reset-sheet)
* Select a sheet and click on the Reset button at the bottom of the grid.   
    [Top&uarr;](#top)
##### [Add Blank Menu Charts](#add-blank-menu-charts)
* Blank menu charts can be added through the menuChart/addBlankMenuCharts page by specifying the 'From date' and 'To date' and clicking on Submit button.   
    [Top&uarr;](#top)
##### [Meal Count](#meal-count)
* Select a menu chart and click on the 'Meal Count' button at the bottom of the grid. The Meal Count dialog will appear. This dialog displays the Individual categories, number of devotees for each Individual category, each item in the menu chart consumed by each Individual category and the total quantity of each item required to be cooked. The individual categories who take that particular meal on that day are displayed depending on the Meal [Schedule](#schedule) mentioned earlier. Number of devotees for each individual category is to be entered. Item per devotee is displayed from the [Consumption](#consumption) mentioned above. It is displayed as 0.1 by default if the consumption for the recipe for the individual category is not set. It can be modified on this dialog. The quantity for each individual category and the total quantity of each item is calculated depending on the values of number of devotees and item per devotee.   
    [Top&uarr;](#top)
##### [Print Menu Chart](#print-menu-chart)
* Select a menu chart and click on the Print button at the bottom of the grid.
* The values in the [Meal Count](#meal-count) dialog mentioned above (except the consumption) for each meal along with the recipe of each item in the meals are displayed in the 'Print Menu Chart' dialog and printed on clicking the Print button on the dialog.   
    [Top&uarr;](#top)
##### [Total Items](#total-items)
* Select a menu chart and click on the 'Total Items' button at the bottom of the grid.
* 'Total count menu chart' dialog is displayed which shows the total items and price per item required for each recipe in each meal for the menu chart. Total price for each meal and the grand total for the day are also displayed.   
    [Top&uarr;](#top)   
***   
## [Reports](#reports)   
Following reports are available:
### [Consumption Report](#consumption-report)
Consumption of each recipe by the specified individual category from the specified date to the specified date are displayed as the report result.   
[Top&uarr;](#top)   
### [Item Count Report](#item-count-report)   
Total quantity and total price of each item required and also the grand total price from the specified date to the specified date are displayed as the result of this report.  
[Top&uarr;](#top)   
*** 


