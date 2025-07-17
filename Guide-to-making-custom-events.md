# Basics

## Event

- Conditions - Are defining when the event can trigger.
- Behaviours - Are defining what actions will events do.
- Context - Contains info about the event (player, cause and others), some behaviours can change it.

Events can have multiple conditions/behaviours.

### Event structure
- `name` - Event's name.
- `description` - Event's description.
- `behaviours` - Event's behaviours.
- `run_conditions` - Conditions that tell when it'll start the event.
- `queue_conditions` - Conditions that tell when it'll add the event to queue.

Events are always added to the queue before running.

### Blank event
```jsonc
{
  "name": "",
  "description": "",
  "behaviours": [],
  "run_conditions": [],
  "queue_conditions": []
}
```

### Queue system
When the event is triggered, it checks it's `queue_conditions` and if they are `true` it adds event to queue.

Event is in queue until `run_conditions` are `true` and after that `behaviours` are executed.

### Example event

The event below will be added to queue at day and started once the night will come.

On activation it will teleport player in it's context to (~ ~1000 ~).

```jsonc
{
  "name": "Cool Event!!",
  "description": "Event that is really cool and fun",
  "behaviours": [
    // teleporting the player to ~1000.
    {
      "type": "e418:teleport_player",
      "relative": true,
      "x": 0,
      "y": 1000,
      "z": 0
    }
  ],
  "run_conditions": [
    // Starts only at night.
    {
      "type": "e418:is_night"
    }
  ],
  "queue_conditions": [
    {
      // This condition inverts the output of it's internal conditions.
      "type": "e418:not",
      "conditions": [
        // Starts only at night but it's inverted so at day.
        {
          "type": "e418:is_night"
        }
      ]
    }
  ]
}
```

## Registry

Contains events and tags

- Intrusiveness - Certain chunks have (or will have) different intrusiveness levels. (higher intrusiveness = higher chaos)
- Tag - Tags mostly define when the event in the registry is going to be called

### Registry structure
- `tags` - Tags that define when events could be triggered. (like intrusivness and registries)
- `events` - Events to execute.

### Blank registry
```jsonc
{
  "tags": [],
  "events": []
}
```

### Example registry
Registry below will trigger randomly on a certain player and on all intrusiveness levels.

While this is not strictly a requirement, We encourage addon creators to put their events into intrusiviness categories to comply with our design principles.

`random.player` only triggers one event at a time.

```jsonc
{
  "tags": [
    "random.player",
    "intrusive.intrusive_0"
  ],
  "events": [
    "test:cool_event"
  ]
}
```