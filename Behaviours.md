> :warning: This page is outdated, we will make updates to these once we finish the core parts & fix bugs.
> 
> :blue_book: For now, you can click these to see the implementations (and expected arguments) of [behaviours](https://github.com/5w14/e418/tree/development/common/src/main/java/ru/maxthetomas/e418/behaviour/impl), [context mutators](https://github.com/5w14/e418/tree/development/common/src/main/java/ru/maxthetomas/e418/behaviour/contextmutators/impl) and [conditions](https://github.com/5w14/e418/tree/development/common/src/main/java/ru/maxthetomas/e418/condition/impl).

## `e418:broadcast_message`

- `message`: Component - The message to broadcast
- `source`: MessageSource (default: `CHAT`) - The source of the message

## `e418:break_atlas`

*no arguments required*

## `e418:cancel_time_skip`

*no arguments required*

## `e418:debug_print_context`

*no arguments required*

## `e418:disable_night_skip`

*no arguments required*

## `e418:execute_command`

- `command`: String - The command to execute
- `as_player`: boolean (default: `false`) - Whether to execute the command as the player

## `e418:execute_event`

- `event`: ResourceLocation - The event to execute

## `e418:game_crash`

*no arguments required*

## `e418:meta_paranoia`

*no arguments required*

## `e418:modify_held_item_components`

- `components`: DataComponentPatch (default: empty) - The components to modify

## `e418:mutate_context`

- `mutators`: List of ContextMutators - The mutators to apply
- `behaviours`: List of PreActiveBehaviour - The behaviours to run after mutation
- `run_conditions`: List of ICondition (default: empty) - Conditions to run the behaviour

## `e418:play_sound`

- `sound`: ResourceLocation - The sound to play
- `volume`: float (default: `1.0`) - The volume of the sound
- `range`: float (default: `16.0`) - The range of the sound
- `pitch`: float (default: `1.0`) - The pitch of the sound
- `source`: SoundSource (default: `AMBIENT`) - The source of the sound

## `e418:prevent_chat_usage`

- `use_context`: boolean (default: `false`) - Whether to use context

## `e418:set_moon_texture`

- `texture`: ResourceLocation - The texture to set for the moon

## `e418:set_shader`

- `shader`: ResourceLocation (default: `empty`) - The shader to set

## `e418:set_sun_texture`

- `texture`: ResourceLocation - The texture to set for the sun

## `e418:show_toast`

- `title`: Component - The title of the toast
- `description`: Component (default: empty) - The description of the toast
- `stack`: ItemStack (default: `AIR`) - The item to show in the toast

## `e418:snow_override`

*no arguments required*

## `e418:stop_event`

*no arguments required*

## `e418:teleport_player`

- `x`: NumberProvider - The x coordinate to teleport to
- `y`: NumberProvider - The y coordinate to teleport to
- `z`: NumberProvider - The z coordinate to teleport to
- `level`: ResourceLocation (optional) - The level to teleport to
- `relative`: boolean (default: `true`) - Whether the coordinates are relative

## `e418:timeout`

- `ticks`: NumberProvider - The number of ticks to wait

## `e418:wait_for_conditions`

- `conditions`: List of ICondition - The conditions to wait for
- `behaviours`: List of PreActiveBehaviour - The behaviours to run when conditions are met
