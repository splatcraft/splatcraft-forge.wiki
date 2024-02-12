`/stage` is a command that manages [stages](https://github.com/splatcraft/splatcraft-forge/wiki/Stages)

## Syntax

- `/stage ... `

  - ` ... add <name> <from> <to>`
    > Creates a stage

  - ` ... remove <name>`
    > Deletes a stage

  - ` ... settings <stage> <setting> [value]`
    > Changes the [settings](https://github.com/splatcraft/splatcraft-forge/wiki/Stages#settings) of a stage

  - ` ... teams <stage> ... `
    - ` ... get <teamName>`
      > Displays ink color of a team in chat
    - ` ... remove <teamName>`
      > Deletes a team from the stages and removes tags from blocks tagged the team
    - ` ... set <teamName> <teamColor>`
      > Creates a team or sets a team's color

  - ` ... warp <stage> ... `
    > Teleports players to a stage evenly
    - ` ... [<setSpawn>] ... `
      > Whether a player's respawn point should be set to the spawn pad they teleport to. Defaults to false
      - ` ... any`
        > Teleports players to any spawn pad indifferent of the player's ink color
      - ` ... color <color>`
        > Teleports players to any spawn pad that matches the ink color of the `<color>` argument, indifferent of the player's ink color
      - ` ... self`
        > Only Teleport players to spawn pads that match their own ink color. Default option
      - ` ... team <team>`
        > Teleports players to spawn pads tagged as part of the team specified in `<team>`