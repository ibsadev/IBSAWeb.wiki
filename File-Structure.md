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
|   |   |   |--images  (images for each component can go here
|   |   |   |  |--<images>.png
|   |   |   |
|   |   |   |--About.js
|   |   |   |--About.css
|   |   |   |--... (Other Components for the corresponding component goes here
|   |   |   
|   |   |   
|   |   |-- Events
|   |   |   |--Events.js
|   |   |   |--Events.css
|   |   |   |--...
|   |   |   
|   |   |   
|   |   |-- Home
|   |   |   |--... (same folder pattern as the above)
|   |   |   
|   |   |-- ...
|   |    
|   |-- styles
|   |   |--App.css (Declare global styles here, like fonts, etc ) 
|   |   
|   |-- App.js
|   |   
|   |-- index.js
```         