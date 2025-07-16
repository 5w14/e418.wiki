# Basics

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