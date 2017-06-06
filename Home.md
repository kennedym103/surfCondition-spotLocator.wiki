# High Level Game Plan

## About

This project will use the **[magic seaweed](http://magicseaweed.com/developer/api)** API to extract surf conditions data.

This application will grab user's location and serve the best - to - worst surf breaks closest to you

This will be a mobile-first responsive app

## Data

This project will need information regarding supported spots and user's location.

You will need:

1. user's geolocation data
2. a list of **ALL** spot names and corresponding ids and lat/lng locations

## User Flow

1. User opens up app
2. User is prompted for geolocation info
3. Assuming user grants access, app performs a query to find closest spots that aren't too far away from user
4. App lists the spots in order from closest to farthest and maybe other metrics like "best" to "worst", etc
5. On click of a spot, user is taken to the magicseaweed page about the spot OR is kicked out to google maps app with turn by turn directions to the spot

## How to approach

1. Write functions that will take the spot info and create a JSON object for all the spots with ids, lat/lngs, etc
2. Write the distance query function (you will have to google search for this)
3. Render stuff after you are sure the distance query functions return the correct spots