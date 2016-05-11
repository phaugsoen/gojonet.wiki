



# GojoNet iOS App #


I am using Apples Testflight mechanism for distrubuting the app. This is NOT App Store,
it's intended for beta testing and such.

The app requires iOS 9.3 or later to be installed.

The app is only in English (for now). But would be possible to use the Ethiopian
languages and fonts.

I have as a starting point used the Swedish Hemnet app (looks very alike right now).


## Features in the app ##

When first started the app list ALL properties stored in the database. Right now the
search mechanism isn't used. 

It uses Apple's CloudKit to store data. This back-end is free to use as long as we don't use
extremely amounts of data later on.

### Buttons and menus ###
At the top left are a button (with a man) that exposes a new view which contains
user settings and div information and tools.

The button "Later" shows an popover menu that can be used to sort the list in different ways.

The save button does not work.

Using the segment buttons map/list it possible to chose how the properties should be shown,
as a list or in a map.


The search button exposes a new view with search options. This isn't used right now. 
Though its possible to enter cities/areas in Ethiopia in the field and get completion for
possible search terms (for test).

The black round button at the lower left changes the way the properties are displayed. As
a list or as larger "cards".

Tapping an object in the list brings up a new view showing details about the prop.

The new view contains a table/list with all details about the property (scrollable).

The (unfilled) star is there for marking a property as favourite for easy access later
(does not work right now). There is also a share button to make it possible to mail/text
the property to someone (does not work).

I am NOT sure if all the attributes are interesting or if some are missing etc. Need help
with this.

The field above the blue button "Show more" can contain a lot of text if we want. The 
purpose of the button is to expand the view.

For every property there are information about the broker/agent, his phone, email and also
name/address of the company. It is possible to directly call or email the agent by
tapping either the phone numer or the blu button. (phone work, not email)

Tapping the address of the firm shows it in the map (does not work).

At the bottom there are a small mini map that show the location of the property.

When showing the detail view, its possible to swipe left/right to browse the
previous/next property in the list without going back in the app.

When tapping the image at the top a new view appears. The gallery. Its quite
obvious how that works, swiping and sharing etc. The gallery can be closed by 
dragging the image out of the screen (or tap the cross)



## Gallery ##
All photos are stored at Flickr.com on an special account 
gojophotos@yahoo.com
with password XXXXX


## Things we have do do later on ##

* Right now the only way to enter data to the system is by using the Cloudkit
dashboard at Apple. 

https://icloud.developer.apple.com/dashboard/?environment=development#iCloud.se.haugsoen.gojonet

We will need som better/easier way to do this later on (from the App?)





## Information I will need ##
* Attributes of an property
I have used the same attributes as in the Swedish Hemnet app, maybe not the
same in Ethiopia!?




## Misc ##

Apple's CloudKit framework is used for storing data about properties. This is totally
free as long as we don't store extremely large amounts of data :)



## Problems that can be observed ##

- Sometimes when the app is started and the props are being loaded (the activity spinner
shown) there can be a "network error". Don't know why right now.
