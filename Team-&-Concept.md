## Team
This project was build by 2 students during the web development minor 19-20 at the Hogeschool van Amsterdam.

* [Leroy van Biljouw](https://github.com/SqueezyDough)
* [Damian Veltkamp](https://github.com/damian1997)

## Concept
Medscan gives people the ability to retrieve crucial information about their medicine either by scanning the box or by manual searching for the medicine name or registration number.
Medscan uses OCR (optical character recognition) in order to read text from an image, we then identify the usable words from the image which we can use to get a matching medicine
from out dataset.

### Screens

__Home screen__
Based on the requirements we knew we had to have at least 2 kinds of inputs in order to be able to say that everyone can use the application to find their medicine.
The main way of searching for your medicine would be scanning the medicine box either for the registration number or the name of the medicine, but not everyone has a
camera on their device so we decided to also implement a manual search that uses a text box. On the home page we tell the user the different ways of retrieving their
medicine information and that previously viewed medicines can be seen even when you are offline.

TODO IMAGE HOME

When a user has disabled their javascript we notify the user that he is not able to use the scanner because this is all written with clientside javascript, we give the user a link
to the information he needs in order to turn on his javascript or the ability to perform the manual search.

TODO IMAGE HOME NO JS

After retrieving the information about a medicine the medicine will be stored in local storage of the user so the user can easily look back at its search history and even look up
these medicine when there is no Internet connection, this is really useful when the user is traveling and has no connection but still needs the information.

TODO SEARCH HISTORY

__Scanner page__
On the scanner page we give the user some information about getting the best result from the scanner, we tel them 4 ways to improve the result.
* Make sure the name or registration number is clearly visible in the preview window
* Make sure there is good lighting
* Make sure there is as little useless text on the screen as possible
* Try to move as little as possible

TODO SCANNER PAGE EMPTY STATE IMAGE

When a user makes sure all 4 of these criteria are met he/she will get the best result and will get to see what the OCR has scanned that matched with a medicine in our dataset.
There are 3 possibilities:
1 The OCR scanned only the name of the medicine
2 The OCR scanned the name of the medicine and some additional words that may improve the search
3 The OCR detected a registration number prefix so it detects the registration number and searches in the dataset

The text highlighted in green is the main word or registration number that matched with a medicine from our set, the word highlighted with grey is a additional word that further improved the result but
is not the main key word.

TODO SCANNER PAGE SCANNED MAIN AND ADDITIONAL WORDS

TODO SCANNER PAGE REGISTRATION NUMBER FOUND

__Overview page__
On the overview page the user can manually search for their medicine by either filling in the registration number or the name of the medicine.

TODO OVERVIEW PAGE FILTERED

When the user has found their medicine they can click to view more information and they will see the active ingredient of the medicine and a PDF file to the CMI (consumer medicine information) leaflet of the medicine.
TODO OVERVIEW PAGE DETAIL OVERLAY
