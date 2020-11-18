This is a full stack technical test we use as part of the hiring process at Habitat Logistics - it should take somewhere between 6-8 hours depending on your choice of stack and overall experience.

## Summary

A core part of our business is the ability to efficiently route our runners between restaurant pickups and customer deliveries, including 'batched' orders (runner has 2+ orders in their queue simultaneously). Dispatchers being able to visualize a runner's route is crucial to a smooth operation.

**The goal of this challenge is to build a small app to enter and visualize a route. You can use the React/Typescript/Node.js boilerplate at the root of this repo OR with the frameworks/tools of your choice, no penalty either way!**

The app will have two different components:
- **TaskEnter** - Address input using [Google's Places Autocomplete widget](https://developers.google.com/maps/documentation/javascript/places-autocomplete). Task should be able to be marked as a pickup or dropoff, and submitted to **TaskList**
- **TaskList** - Ordered set of tasks that can be resorted (Pickup=>Dropoff=>Pickup=>Dropoff to Pickup=>Pickup=>Dropoff=>Dropoff)
- **TaskMap** - Display Pickup and Dropoff markers in order, with route in between, using this [example](https://developers.google.com/maps/documentation/javascript/directions) + the additional parameters of Google's [DirectionService API](https://developers.google.com/maps/documentation/javascript/directions#DirectionsRequests) for waypoints.

This challenge should take anywhere from 5-15 hours, depending on your experience :)
