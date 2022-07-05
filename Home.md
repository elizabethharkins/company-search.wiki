Welcome to the company-search wiki!

# Project Notes

## **General**

* I used VS Code for this project 
* Client may be run with “live-server” extension in VS Code or “npm start”
* Server may be run with “npm start” or “npm run dev”

## **Thoughts**

I am in process with …

Client
* create alternate display for “no results/matches”
* pull alternate list from db/account/user’s favorites, etc if the api is down or something
* some sort of state management
* use React.useParams or URLSearchParams, and complete calls/routing 
* complete error/success messaging/displays for user as needed
* pagination
* further polymorph components

Server
* complete routing
* add error handling, middleware functionality, logging

## **New Feature: Job “Liking”**

Client
<br/>
The user could select/deselect an icon (filled/unfilled) on an individual job's page to signal a favorite, trigger a boolean -- or utilize a more text-specific CTA, ie, "Add to Favorites"/"Remove from Favorites" to achieve the same purpose. 

React or similar could be used (const [favorite, setFavorite] = useState([])/useState(boolean); a custom useToggle hook) within a (to-be-created) job component, along with addToFavorites() and removeFavorites() methods, to set/unset the boolean. With the routing, data pull enabled, and upon logging in to their account, a user could view a list of a company's jobs results that include the visual (icon) on the card/tile by the job's name. The icon-button on the card/tile would ideally have the same (boolean) functionality as the button provided on that (individual) job's display page. 

The user may also enjoy collecting these "favorites" to a favorites display/page -- and/or viewing the number of favorite jobs saved according to company somewhere on the company's page or on a company's card/tile (number of jobs favorited in the top-right). Perhaps a list of results could be sorted by companies where the user has saved the most favorites. 

Server
<br/> 
REST or GraphQL, with TypeScript data modeling (interfaces, types, classes), could be used to formulate the concepts of user, companies, jobs, etc for a semantic backend. Depending on need/flexibility, a relational or non-relational database could be used to store and update user account data.

The action of adding/removing a favorite job might be resolved through a patch request to an account api -- updating a user's preferences (by means of adding a "favorite" property to the relevant data objects ... maybe each job object contains a "favorite" prop and each company a "numberOfFavorites" prop) -- and ultimately storing the info in a database.  

