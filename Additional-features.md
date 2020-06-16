### Additional features

__Manual search__

To make our app usable for everyone we implemented a manual search option for people who don't have a camera on their device. The manual search is done
with a textbox where the user can type in the registration number or the name of the medicine. This search functionality makes use of Algolia which is a
lightning fast searching service that offers a full suite of API's that handles all the searching logic for our manual search.

##
__Manifest__

For our project we added a manifest.json file in which we declare meta data about our application, we did this so that people will see our logo when they
decide to download our application to their homescreen.

##
__Offline support__

##
__Caching__

##
__No js mode__

When a user disables their javascript we notify them that they can't use some features of our application, we give them the information they need in order to readable their
javascript or a alternative method to still get the information they want without having to enable their javascript.

##
__Gzip compression__

On our server we have enabled Gzip compression to reduce the size of the response body the server sends, this increases the performance of our website.

##
__Minification__

To enhance the performance of our application we made sure to minify all our CSS, Javascript and HTML. This reduces our bundle size thus making the time to load less.

##
__Search history__
