## Plan of requirements
In the plan of requirements we will show the shareholders, user and technical requirements for this project.

### Voorhoede requirements
* Ability to scan a medicine box to retrieve the correct information about the medicine
* Being able to use your web cam or camera's on your mobile phone
* The user needs to be able to retrieve the registration number, name and active ingredient of the scanned medicine
* Application needs to have at least a homepage, scanner page and results page
* If something goes wrong when retrieving the medicine data or if the data is not complete the user needs to be notified with the use of error handling

Optional requirement(s)
* Create a overview page where the user can do a manual search via a text box if the user has no camera

### User requirements
* Getting information about how to use the web application
* Being able to retrieve data about my medicine in multiple ways
* Being able to see the if the retrieved data is actually the correct data
* Not having to wait a long time for the medicine data to be retrieved
* Knowing what has been scanned with the camera and how accurate the scanned text is
* If something goes wrong when retrieving the medicine data I want to be notified on what to do
* If the medicine data is not complete I want to be notified of what data is missing

### Technical requirements
* Search engine that handles all the normal search queries
* Custom self build search engine that handles more complex search queries
* Relational database that has clusters of medicines and clusters that look similar to each other based on string similarity
* Optical character recognition package that handles the camera functionality
* Local storage implementation so the user can look at previously viewed medicine
