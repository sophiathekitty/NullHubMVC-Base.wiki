ok. i'm going to be honest. i've used some MVC libraries... but that was like a decade ago. so this is all being designed around what i kinda remember about the conventions... but i'm mostly just building all this because it's easier to make something that works for me than try to learn how everybody else actually does it.

# folders
mostly this is about organizing the php code into a folder hierarchy that makes it easier for me to find where different functions are
## api
this is where all the apis for loading and posting data
## app
this is where i think the single page web app goes. all of the app's js, css, images, etc go here
## extensions
this is where secondary apps can go. in theory nesting forever?
## helpers
this is where i've been putting stuff like cronjobs
## includes
this has a main.php file that automatically includes all the files in the models, modules, and views
## models
this is where i'm putting all of the functions that talk directly to the database
## modules
this is where i'm putting the functions that do stuff with the data loaded from the model functions. aggregating multiple models into more complex objects. and some stuff like loading remote data or other special functions.
## templates
this folder holds html templates for building the ui in the single page app. i think i'll make sure there's an api that loads a list of these into a json that facilitates some fancy template loading and caching system that i kinda started working on... might be nice for loading expansion's stubs into the hub app. at least that was the idea.
## views
contains a function for easily displaying the api's output as json.