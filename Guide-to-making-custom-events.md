# Basics

This guide will teach you how to create a custom event and add it to the random
event engine. We already assume you know at least a little about creation of
data packs and Minecraft data models.

The event structure is defined in a datapack. You can create your custom events
and registries wihtin `events` and `event_registries` directories respectively.

```
pack.mcmeta
data/
  example/
    events/
      cool_event.json
    event_registries/
      custom_registry.json
```

## Term definitons

- Event registry - a list of events.
- Event - a gameplay event that could be triggered by an event engine.
- Event engine - an engine that could trigger events, like randomly or on a
  chat message.
- Behaviour - an action that could affect the world, for example, sending a
  message in chat.
- Condition - a check for specific conditions within the context.
- Context - a data storage that is used when the event is executed.

## Event

Any interaction with the gameplay is done through a gameplay event. An event
definition has conditions for adding the event to the event queue, conditions
for running an event, behaviours that will be executed when event is run.

Whenever an event is run, the event execution context gets created. Context
contains information about the current execution, like the player, location or
what caused it. Some behaviours can modify the context, like selecting a random
player or location around one.

### Event structure

```ts
{
    name: string,
    description?: string,
    behaviours: Behaviour[],
    run_conditions: Condition[],
    queue_conditions: Condition[]
}
```

- `name` - Event's name.
- `description` - (optional) Event's description.
- `behaviours` - Event's behaviours.
- `run_conditions` - Conditions that tell when it'll start the event.
- `queue_conditions` - Conditions that tell when it'll add the event to queue.

Both `name` and `description` are not shown to the player. They are for ease of
use only.

The `Behaviour` and `Condition` types are objects with the `type` field in
them. Some behaviours and conditions have arguments, which should be defined in
the same object. You can see an example below in the full event definition.

### Queue system

Once an event is triggered, the mod checks whether all of the
`queue_conditions` are true. If so, the event gets added to the queue.

Whenever the event is in queue, on every game tick, the `run_conditions` are
checked, and if all of them are true, the event is run.

### Example event

The event below will be added to queue at day and started once the night comes.

When executed, it will teleport player in it's context to (~ ~1000 ~).

```jsonc
// events/cool_event.json
{
  "name": "Cool Event",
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
    // Event starts only at night.
    {
      "type": "e418:is_night"
    }
  ],
  "queue_conditions": [
    {
      // This condition inverts the output of it's internal conditions.
      // Event can be added to queue only at day
      "type": "e418:not",
      "conditions": [
        // Added to queue only at night
        {
          "type": "e418:is_night"
        }
      ]
    }
  ]
}
```

## Registry

Event registries are weighted lists of events, that have specific tags.

Tags are definitions of actions that could trigger an event within the
registry. For example, a registry with `action.minecraft.chat_message` will be
considered when picking an event when a chat message is sent.

You can also define the intrusiviness level within the tags. Intrusiveness tags
include `intrusive.intrusive_1`, `intrusive.intrusive_2` and
`intrusive.intrusive_3`. You can think of this values as minimal, normal and
high.

> While this is not a strict requirement, we encourage creators to specify the
> intrusiviness level of their events to comply with the mod's design
> principles.

### Registry structure

```ts
{
    tags: string[],
    events: string[]
}
```

- `tags` - Tags that define when events could be triggered.
- `events` - Events to execute.

### Example registry

Registry below will trigger randomly on a certain player and on all intrusiveness levels.

`random.player` tag specifies that the event will be triggered by a player
random engine.

*TODO: actually make intrusiviness work lol*

```jsonc
// event_registries/custom_registry.json
{
  "tags": [
    "random.player",
    "intrusive.intrusive_all"
  ],
  "events": [
    "example:cool_event"
  ]
}
```
