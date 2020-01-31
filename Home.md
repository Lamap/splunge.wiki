# Splunge visions

## The present
### The application works more or less fine with
* 1-200 images
* 50-100 signs on the map
* 10 archived maps loaded as 1 piece of image
* firebase provided data and authentication
* admin functionalities with 1 user at the same time

### Known downsides are
* unstable googlemap markers handling
* not stable scalability, problems are expected with more items
* improvable UX: how to present images and maps the most understandable way
* missing features like image tagging, searching on images


## First Step Vision - stabilizing
* upgrade to latest tech stack (angular, cli, dependencies)
* find stable solution for map sign handling, focusing on
** custom icons with easy state handling
** rotatable, transparent shapes under the signs
** important: clustering, stable handling of any-many sings
* optimize the map sign highlighting (from image to sign flow)
* decrease the number of archive maps for a few interesting
* fill the app with publishable free data focused on Tabán
* optimize data transfer

## Second Step Vision - focusing on map handling
* optimize map-UX
** easy comparison
** simple and transparent structure of items
** good visualization of ages
* optimize display
** serve map overlays as tiles (map service)

## Third Step Vision - images
* work on image display UX
** listing of images - scalable: any many
** enlarged versions of images
* work on image integration
** simple gateway for importing external images into the app's DB
* introduce tags on images: adding (admin) and searching (public) functionalities

## Far-far Vision - open for community
* commenting under images
* provide way of community suggestions of location, description
* stable hosting
* real integration with a big data holder like Fortepan
