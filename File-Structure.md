# Front End file structuring

```
frontend
|
|-- public
|   |-- index.html
|   |-- favicon.ico
|   |-- ...
|
|-- src
|   |
|   |-- components (each folder in the about contains all the.js, an
|   |   |
|   |   |   
|   |   |-- About
|   |   |   |--About.js
|   |   |   |--About.css
|   |   |   |--... (Other Components for the corresponding component goes here)
|   |   |   
|   |   |   
|   |   |-- Events
|   |   |   |--Events.js
|   |   |   |--Events.css
|   |   |   |--... (Other Components for the corresponding component goes here)
|   |   |   
|   |   |   
|   |   |-- Home
|   |   |   |--Home.js 
|   |   |   |--Home.css
|   |   |   |--... (Other Components for the corresponding component goes here)
|   |   |   
|   |   |-- ... (Other Components for the corresponding component goes here)
|   |    
|   |-- styles
|   |   |--App.css (Declare global styles here, like fonts, etc ) 
|   |   
|   |-- images
|   |   |-- ..Contains all the static image files needed for Components
|   |   
|   |-- App.js
|   |   
|   |-- index.js
```         
# Back End file structuring

```
root
|
|-- middleware (all middleware implementations go in here)
|   |-- middleware.js
|   |-- ..
|
|-- routes (server routes/endpoints)
|   |-- user.js
|   |-- login.js
|   |-- ..
|
|-- models (Mongoose models)
|   |-- User.js
|   |-- Course.js
|   |-- ..
|
|-- shared (Files containing constants/functions that can be shared/reused across modules)
|   |-- ..
|
|-- static.js (Static file routing for deployment)
|
|-- app.js (Entry point for backend/server)
```         