# fabnet *[community fabrication network]*
a map of places where you can make things


## what fabnet is

fabnetwork.app *(if domain available)* is a map-based interface for discovering fabrication-capable locations

* makerspaces
* libraries
* labs

click a location → see what tools they have
(#3dprinting, #cnc, #resinprinter, etc.)

no accounts
no tracking
no marketplace

just:
where can i make stuff near me?

<img width="2170" height="1208" alt="image" src="https://github.com/user-attachments/assets/576a4cff-048a-4026-a2cb-659e5f02dbef" />


 

## inspiration

* ui + interaction model inspired by queeringthemap.com
* v2 concept inspired by hack club's [print legion](printlegion.hackclub.com)

queering the map showed how a map can act as a living layer of space (+ awesome density view) without identity or accounts 
fabnetwork applies that idea to physical fabrication infrastructure

 

## how it works

* full screen map ui
* pins represent real-world fabrication locations
* tags represent capabilities (#cnc, #3dprinting, etc.)
* clicking tags filters the map
* “more info” opens a side panel (no redirect)

cities:

* san francisco (primary dataset)
* los angeles, new york city, boston (expanding)

<img width="2159" height="1213" alt="image" src="https://github.com/user-attachments/assets/00dcfd12-af87-4eee-9994-31f7970147ec" />
<img width="2172" height="1200" alt="image" src="https://github.com/user-attachments/assets/de2821e8-fa1b-4edd-817f-0b4fff9a827a" />





 

## principles

* no login
* no user accounts
* no identity layer
* no tracking
* manual location input only

backend exists for places, not people

<img width="2164" height="1201" alt="image" src="https://github.com/user-attachments/assets/ddcb9698-809b-433f-aa1f-769a9d9cfcfa" />
<img width="2167" height="1201" alt="image" src="https://github.com/user-attachments/assets/cfd8eba2-e185-4396-80a7-4cf7637e9aa1" />

## student mode

student mode adds a campus fabrication layer on top of the map

when enabled:

* university labs, libraries, and makerspaces appear alongside public locations
* these show up as purple pins
* they are included in all filtering and tag interactions

this is not a separate view

it extends the map so students can see:

* public fabrication spaces
* campus-access fabrication spaces

at the same time

<img width="2146" height="981" alt="image" src="https://github.com/user-attachments/assets/422e208c-7f2d-4dc0-b40b-686e1255c1a0" />
<img width="2159" height="1206" alt="image" src="https://github.com/user-attachments/assets/4def52a5-5abc-4e85-90a6-eba77c661516" />


### school selection

you can select your school to surface relevant campus locations

* supports universities and community colleges
* includes labs, libraries, and campus facilities
* may include access rules (student-only, restricted, etc.)

this does not hide other results
it helps contextualize what is available to you

### data + submissions

university locations follow the same model as all other locations:

* tagged with capabilities (#3dprinting, #cnc, etc.)
* editable via submission flow
* require a source for verification

submissions are reviewed manually before being added

### why it exists

most campus fabrication resources are:

* undocumented
* buried in university pages
* hard to discover

student mode makes them visible

without separating them from the rest of the map



 

## tech stack (v0/v1)

- frontend: react (typescript)
- maps: openstreetmap tiles + leftlet / mapbox gl render
- backend: supabase (database only, no auth)
- api: lightweight server functions (/api)
- styling: tailwind

 

## data model

locations:

* name
* city
* lat / lng
* type (library / makerspace)
* capabilities (tags)
* membership info
* source url

submissions:

* location name
* suggested change
* source url (required)
* notes

submissions are reviewed manually

 

## contributing

you can suggest updates directly in the app

* submit a change
* include a source
* it goes into a review queue

no accounts required

this is closer to a tip line than a wiki system

 

## roadmap

v1:

* expand coverage across us cities
* improve filtering + search
* better data quality

v2:

* [local.fabnetwork.app](v2.md)
* distributed creator network
* routing fabrication jobs to nearby makers

inspired by print legion, but without identity-heavy systems or a rails backend



## closing thoughts

this is not a marketplace
this is not a social network
this is a map

 

## license
tbd
