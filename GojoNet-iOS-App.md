# GojoNet iOS App #
_This is a very simple and rough description of the iOS app prototype._

* Apples _Test flight_ mechanism is used for distribution of the app. This is NOT App Store, it's intended for beta testing and development and is by invite only.

* The app requires iOS 9.3 or later to be installed.

* The app is only in English (for now), but it is possible to use the Ethiopian languages and fonts later on.

* The Swedish _Hemnet_ app has been used as a starting point (looks very alike right now).


## Features in the app ##

When first started the app will list _all_ properties stored in the back-end database. Right now the
search mechanism isn't used, though there are a search button.

It uses Apple's CloudKit framework to store data. This back-end is free to use as long as we don't use
"extreme amounts" of data later on.

This means that the user has to be logged in to iCloud on the phone (which everyone usually are). Later on
this makes it possible to have separate access roles for normal users/customers and admin/owners.

### Buttons and menus ###
At the top left are a button (with a man) that will show a new view which contains
user settings and div information and tools. Most of there is not yet functional.

The blue button "Later" shows a popover menu that can be used to sort the list in different ways:
* price
* size
* time on market
* rooms

---
* The save button does not work, it's intended use is to save the current search for later use (the filter, not the answers/properties)

* Using the segment buttons **map/list** its possible to chose how to show the properties, as a list or in a map. Later on it should be possible to click on a property in the map and get the detail view. Right now nothing happens.


* The search button shows a new view with search options. This isn't used right now. 
Though its possible to enter cities/areas in Ethiopia in the field and get completion for
possible search terms (for test). This search view could be very extensive.

* The black round button at the lower left changes the way the properties are displayed. As
a list or as larger "cards".


* Tapping an property in the list brings up a new view showing details about the prop. On iPhone 6S/iPhone 6Splus its possible to use 3D-touch to peek on a preview of the datail view.

The new view contains a scrollable table/list with all details about the property.

* The (unfilled) star is there for marking a property as favourite for easy access later
(does not work right now). There is also a share button to make it possible to mail/text
the property to someone (does not work).

* I am NOT sure if all the attributes are interesting or if some are missing etc. Need help
with this.

* The field above the blue button "Show more" can contain a lot of text. The 
purpose of the button is to expand the view to show it all.

* For every property there are information about the broker/agent, his phone, email and also
name/address of the company. It is possible to directly call or email the agent by
tapping either the phone numer or the blu button. (phone work, not email)

* Tapping the address of the firm shows it in the map (does not work).

* At the bottom there are a small mini map that show the location of the property (does not work).

* When detail view is shown, its possible to swipe left/right to browse the
previous/next property in the list without going back to the main list/search results.

* When tapping the image at the top a new view appears. The gallery. Its quite
obvious how that works, swiping and sharing etc. The gallery can be closed by 
dragging the image out of the screen (or tap the cross)



## Gallery ##
All photos are stored at Flickr.com on an special account 
_gojophotos@yahoo.com_ with password XXXXX (distributed separately)


## Things we have do do later on ##

* Right now the only way to enter data to the system is by using the _Cloudkit_
dashboard at Apple. 

https://icloud.developer.apple.com/dashboard/?environment=development#iCloud.se.haugsoen.gojonet

(requires login)

We will need som better/easier way to do this later on (from the App itself?)


* **Much more to come...and details**

## Photo uploading ##
All photos are stored at flickr.com. All properties have a _reference number_, eg. H1001.
The app will search flickr.com for photos with that name belonging to the user gojophoto@yahoo.com.

The photos in the gallery have the same namn but with the extension H1001_nnn. 

This makes it very easy to administrate the photos separately from the app data.

The main photo of a property is the one with the earliest upload date. Eg. first upload this picture and have ut as cover image. Later on, upload photos for the gallery with the same ref (eg H2002) but adding _nn at the end.

## Information I will need ##

* I have used the same attributes as in the Swedish Hemnet app, maybe not the
same in Ethiopia!?

* Sample data 

* More to come...


## Misc ##

Apple's CloudKit framework is used for storing data about properties. This is totally
free as long as we don't store extremely large amounts of data :)



## Problems that can be observed ##

- Sometimes at startup, and props are being loaded (the activity spinner
shown) there can be a "network error". Don't know why right now.

- It can also happen that the loading takes some time (10-20s). Normally it would be in 1-2s