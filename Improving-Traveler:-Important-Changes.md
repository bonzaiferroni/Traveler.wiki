These are some important changes to Traveler, the version released on 2017-06-05.

## Static functions

After [this discussion](https://www.reddit.com/r/screeps/comments/6evtfq/serialization_efficiency_for_traveler/dif711e/?st=j3kwrhnq&sh=af209935) I decided to make all the functions on Traveler static. This means that they can be called without a reference to traveler. For example, if you want to assign `travelTo` to the creep prototype, you will do this:

    Creep.prototype.travelTo = function(destination: RoomPosition|{pos: RoomPosition}, options?: TravelToOptions) {
        return Traveler.travelTo(this, destination, options);
    };

## Hostile room avoidance

One thing traveler tries to do is avoid pathing into rooms owned by other players. The original traveler did this by having each creep check whether the room it was in was owned by another player. However, maybe some players want to allow certain rooms that are owned by allies or conquered foes or avoid certain rooms that aren't necessarily owned. 

To make this easier and more consistent with the standard Memory object in screeps, you now work with the object that is supplied by the API when you access `Memory.rooms[roomName]`. To add avoidance, use a statement like this: 

    Memory.rooms[roomName].avoid = 1;

To remove avoidance:

    delete Memory.rooms[roomName].avoid;

If you liked the way creeps will register avoidance rooms automatically when they path into them, that's still in there! You just need to uncomment this line which you will find in `Traveler.travelTo()`

    // uncomment if you would like to register hostile rooms entered
    // this.updateRoomStatus(creep.room);

You can also access the function outside of the travelTo method:

    Traveler.updateRoomStatus(room);

