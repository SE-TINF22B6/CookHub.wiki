Hello backpackers,

This is our **final report** including all links to file- and information locations.

<br> <img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/ffa3f6d2-0d92-441e-9d78-51a62202b6e2" alt="carlos" align="right" width="350" />

> [!tip]
> 
>  We have plenty more information about this project and our team in our [wiki](https://github.com/SE-TINF22B6/CookHub/wiki). 
> 
> <img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/8f38350e-1076-4897-bc16-cc34c823c9ba" alt="wiki_content" width="400" />
>


<br>
<br>

## Frontend

✅ Several fixes on pages

✅ Implementation of the rest of the functionalities (Save button, LogOut button, Submit button

✅ Endpoint of visited recipes is now connected

✅ Added disclaimer for AI generation usage

✅ Updated info- and confirmation popups

✅ Styled the adeventurize dialog

✅ Implemented delete recipe functionality

✅ Implemented section for liked recipes

✅ SignUp page responsive fix

✅ Own- , Liked- and History of Recipes are now being shown in profile

<br>
<br>

## Backend

✅ Fixed delete recipe bug

✅ Implemented delete recipe functionality

✅ Better recipe creation validation

<br>
<br>

# Presentation

<br>

✅ You can find our handout and power point presentation in [Project_Doc/Presentation/](https://github.com/SE-TINF22B6/CookHub/tree/main/Project_Doc/Presentation). 

<br>

<img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/3292a8fa-a0d6-4965-bd9c-9073e50d20ec" alt="wiki"  height="300" /> 
<img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/af3f8fa9-a211-47b3-8e2b-57b2047b4adf" alt="wiki"  height="300" />


<br>
<br>

# Documents

<br>

✅ [Here](https://github.com/SE-TINF22B6/CookHub/tree/main/Project_Doc) you can find all project documents.

![image](https://github.com/SE-TINF22B6/CookHub/assets/113697513/54c89714-63d4-42ce-a035-6ab527164153)

<br>
<br>


# Class diagram & design patterns

<br>

✅ In our [wiki](https://github.com/SE-TINF22B6/CookHub/wiki/Design-principles) you can find the class diagram with corresponding descriptions and applied design patterns. Furthermore you can take a look on the [UML Diagram](https://github.com/SE-TINF22B6/CookHub/blob/main/Project_Doc/UML-Diagram/uml-class-diagram.drawio.svg).

<br>

<img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/c3e62bd0-1b85-45d6-a0a7-6a0cb835e8ee" alt="design_patterns" width="400" />


<br>
<br>

# Semester 3 Recap

Our mid term conlusion you can find [here](https://github.com/SE-TINF22B6/CookHub/discussions/97).

<br>
<br>

# Semester 4 Recap

<br>

### [🔗 Week 1](https://github.com/SE-TINF22B6/CookHub/discussions/123)

- We improved our database schema in the backend
- Our very competent backend team accomplished the impossible by creating endpoints for recipes.
- It is possible to send requests to the backend enpoints for recipes

### [🔗 Week 2](https://github.com/SE-TINF22B6/CookHub/discussions/133)

- Implemented a search bar which shows all recipes from database and if there are already adventurized versions of recipe available.
- API call inculding recipe and predefined prompt is working (answer will not be saved yet).
- Bug fixing: Lazy loading and UI bugs

### [🔗 Week 3](https://github.com/SE-TINF22B6/CookHub/discussions/159)

- Stored the API key into a config file to be ignored by git to avoid exposing sensitive data
- Improved recipe API search function
- Added API endpoint for the returning of the top n recipes (e.g. recommendations)
- Redesign of the page to improve user experience and usage
- Replaced slider with a radio button group to select recipe difficulty
- Replaced star rating with a toggleable heart-button
- Implemented a table to show different adventurerized versions of a recipe
- More bug fixing in frontend

### [🔗 Week 4](https://github.com/SE-TINF22B6/CookHub/discussions/173)

- Updated prompt for ChatGPT to adventurize recipes to [version 1.0](https://github.com/SE-TINF22B6/CookHub/wiki/adventurize-it-%E2%92%B8-%5B-v1.0-%5D)
- Created recipe base data for the CookHub recipe catalog
- Bugfixing in backend: saving database entities, improved serialization for API endpoint results
- Planning of tests and demo
- Started team building activities


### [🔗 Week 5](https://github.com/SE-TINF22B6/CookHub/discussions/200)

- redesigned the FoodForge page 
- implemented a component which opens a dialog popup with Carlos providing additional information/instruction to the current webpage or its functionality
- Created Settings Page which will allow the user to make changes of his username, password and profile picture and to delete his account in the future
- Reworked Profile Page which is planed to show specific user information, recipe favourites, own recipes and recipe history
- Small design changes on NavBar to increase contrast and visibilty
- BugFixed Login Page by removing Material UI components and restructured with vanilla HTML and CSS
- We setup Selenium WebDriver for automated browser testing. Also see our [testing page](https://github.com/SE-TINF22B6/CookHub/wiki/Testing) in our wiki
- Implemented backend logic for login and authentication functionality
- Small changes on database mappings to improve performance
- Team building


### [🔗 Week 6](https://github.com/SE-TINF22B6/CookHub/discussions/219)

- Implemented login functionality
- Fixed misplaced speech bubble of Carlos in the login- and landing page
- Implemented a Help button and SpeechBubble in Food Forge
- Replaced static logo in the NavBar with a funky .gif
- Redesigned NavBar because CookPit didn't like it
- LEN wrote thousands of millions of API tests with xUnit.NET
- Adventurized texts are now saveable in the database
- Created classes for database entities which only include attributes relevant for the frontend
- Fixed bug preventing creation of recipes
- Planned about our metrics: Google Lighthouse, DotCover and NDepend
- [Web Application Monitoring Tools Presentation](https://github.com/SE-TINF22B6/CookHub/blob/main/Project_Doc/Presentation/Web%20application%20monitoring%20tools.pdf)
- Team building

### [🔗 Week 7](https://github.com/SE-TINF22B6/CookHub/discussions/244)

- Fixed some automated redirections from specific pages
- Made NavBar responsive to switch to mobile view when width < 1100px
- Reworked several pages to be responsive for PC, Tablet and Mobile: Landing page, Login page, Impressum and AboutUs
- Adjustments to Carlos_PopUp helper button
- Fixed a bug which prevented the user to log out
- Fixed a bug where adventure texts could not be saved in the database
- We spend some time checking the code to clean it up 
- Team building

### [🔗 Week 8](https://github.com/SE-TINF22B6/CookHub/discussions/289)

- Finished liking a recipe functionality
- Connected endpoint to change username
- Made the pages responsive: Settings, Profile, FindRecipe and MyRecipes
- Done Requests for Account Settings Page: change userName, change password, delete Account and change ProfilePicture
- Some Backend Refactoring
- Created ViewRecipe Endpoints
- Created tests for new Account Requests (xUnit .NET)
- Marc wrote hundreds of millions of Selenium tests
- Had our team retroperspective
- Team building, pair programming

<br>
<br>

## Team Building

< Hier könnte ihr Meme stehen >


<br>
<br>

See you next time! <img src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/ffa3f6d2-0d92-441e-9d78-51a62202b6e2" alt="carlos" align="right" width="100" />

**Your**   <img width="50" alt="image" src="https://github.com/SE-TINF22B6/CookHub/assets/113697513/1a218c37-d3b0-4c88-9ae1-827b5a4eba42">   **Team**  