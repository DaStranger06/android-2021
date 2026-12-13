# Android, 2021

The 24 small apps I wrote in 2021 while learning Android in Java. Each one tries a single idea. They used to be 24 separate repos, and each original commit is still in the history here.

For something closer to a finished app, see [covid-tracker](https://github.com/DaStranger06/covid-tracker).

## Screens and navigation

- **[explicit-intent](explicit-intent)**: Passes text from one screen to another and back
- **[implicit-intent](implicit-intent)**: Opens the browser, camera, contacts, gallery and dial pad, and asks for permission to call
- **[fragments](fragments)**: Home, gallery and slideshow fragments
- **[navigation-drawer](navigation-drawer)**: A side menu with extra screens of my own added
- **[scrolling-property-page](scrolling-property-page)**: A long property-listing layout
- **[views-in-code](views-in-code)**: Builds text, buttons and checkboxes in Java instead of XML

## Lists

- **[custom-list-adapter](custom-list-adapter)**: A two-line list of districts with a hand-written adapter
- **[list-filter](list-filter)**: A list that narrows as you type
- **[list-add-edit-delete](list-add-edit-delete)**: Add, edit and delete items in a list
- **[anime-characters](anime-characters)**: Anime characters with ratings, in a RecyclerView
- **[product-cards](product-cards)**: Product cards with price and rating

## Forms and input

- **[admission-form](admission-form)**: An admission form for the Akatsuki, with a summary screen
- **[email-validation](email-validation)**: Checks whether an email address is well formed
- **[autocomplete](autocomplete)**: Suggestions while you type
- **[time-picker](time-picker)**: Picks a time and sends it to a second screen
- **[adding-calculator](adding-calculator)**: Adds numbers held in an ArrayList

## Saving data on the phone

- **[sqlite-contacts](sqlite-contacts)**: Saves names and mobile numbers in SQLite
- **[sqlite-contacts-full](sqlite-contacts-full)**: The fuller version: add, view, edit and delete, with email

## Talking to a server

- **[volley-first-request](volley-first-request)**: A first web request with Volley
- **[volley-add-customer](volley-add-customer)**: Sends a customer record to a server
- **[volley-customers-full](volley-customers-full)**: The fuller version: add, list, update and delete customers
- **[image-upload](image-upload)**: Uploads a picture and shows it again
- **[two-image-upload](two-image-upload)**: The same idea with two pictures
- **[retrofit-form](retrofit-form)**: Saves a small staff form with Retrofit

## Opening one

Open a single folder in Android Studio, not the whole repo. These use 2021 versions of Gradle and the Android tools, so a current Android Studio will probably ask to upgrade them. The server examples point at test servers from 2021, so expect those requests to fail.
