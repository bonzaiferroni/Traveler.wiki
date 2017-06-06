## `travelTo(creep, goal, options?)`

Move creep to `goal`.

### Arguments
argument | type | description
--- | --- | ---
`creep` | Creep | The creep you want to move.
`goal` | Object | Object with a property `pos: RoomPosition`.
`options` | Object | Optional object with one or more of properties described below

### Options

property | type | description
--- | --- | ---
`ignoreRoads` | boolean | Creeps won't prefer roads above plains (will still prefer them to swamps). Default is `false`.
`ignoreCreeps` | boolean | Will not path around other creeps. Default is `true`.
`ignoreStuck` | boolean | Will not path around other creeps even if stuck. Default is `false`.
`ignoreStructures` | boolean | Will not path around structures. Default is `false`.
`preferHighway` | boolean | Creep prefer to travel along highway (empty rooms in between sectors). Default is `false`
`allowHostile` | boolean | Hostile rooms will be included in path. Default is `false`.
`allowSK` | boolean | SourceKeeper rooms will be included in path. (if `false`, SK rooms will still be taken if they are they only viable path). Default is `false`.
`range` | number | Range to `goal` before it is considered reached. The default is 1.
`obstacles` | Object[] | Array of objects with property `{pos: RoomPosition}` that represent positions to avoid.
`roomCallback` | function | Callback function that accepts two arguments, roomName (string) and ignoreCreeps (boolean) and returns a CostMatrix or boolean. Used for overriding the default `PathFinder` callback. If it returns `false`, that room will be excluded. If it returns a matrix, it will be used in place of the default matrix. If it returns undefined the default matrix will be used instead.
`routeCallback` | function | Callback function that accepts one argument, roomName (string) and returns a number representing the foundRoute value that roomName. Used for overriding the `findRoute` callback. If it returns a number that value will be used to influence the route. If it returns undefined it will use the default value.
`returnData` | Object | If an empty object literal is provided, the RoomPosition being moved to will be assigned to `returnData.nextPos`.
`restrictDistance` | number | Limits the range the findRoute will search. Default is 16.
`useFindRoute` | boolean | Can be used to force or prohibit the use of findRoute. If `undefined` it will use findRoute only for paths that span a larger number of rooms (linear distance >2).
`maxOps` | number | Limits the ops (CPU) that PathFinder will use. Default is 20000. (~20 CPU)