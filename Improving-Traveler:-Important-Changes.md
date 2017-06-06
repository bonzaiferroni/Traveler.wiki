These are some important changes to Traveler, the version released on 2017-06-05.

## Static functions

After [this discussion](https://www.reddit.com/r/screeps/comments/6evtfq/serialization_efficiency_for_traveler/dif711e/?st=j3kwrhnq&sh=af209935) I decided to make all the functions on Traveler static. This means that they can be called without a reference to traveler. For example, if you want to assign `travelTo` to the creep prototype, you will do this:

    Creep.prototype.travelTo = function(destination: RoomPosition|{pos: RoomPosition}, options?: TravelToOptions) {
        return Traveler.travelTo(this, destination, options);
    };

## Hostile room avoidance

One thing traveler tries to do is avoid pathing into rooms owned by other players. The original traveler did this by having each creep check whether the room it was in was owned by another player. To reduce overhead and allow for better customization, I've moved