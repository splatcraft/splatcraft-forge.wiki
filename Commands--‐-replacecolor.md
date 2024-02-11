`/replacecolor` is a command that changes the ink color of ink colored blocks in a region

Note: Inked blocks are not a ink colored blocks

## Syntax

- `/replacecolor ... `

  - ` ... <from> <to> <color> ...  `
    > Replaces the color of ink colored blocks within the specified region to the color specified in `<color>`

    - ` ... keep <affectedColor>`
      > Replaces the color of ink colored blocks within the specified region to the color specified in `<color>`, except for ink colored blocks whose ink color is `<affectedColor>`

    - ` ... only <affectedColor>`
      > Replaces the color of ink colored blocks which ink color matches `<affectedColor>` with the color specfied in `<color>`

  - ` ... <stages> <color> ... `
    > Replaces the color of ink colored blocks within the stage's region to the color specified in <color>

    - ` ... keep <affectedTeam>`
      > Replaces the color of ink colored blocks to the color specified in <color>, except for ink colored blocks tagged the same team as <affectedTeam>

    - ` ... only <affectedTeam>`
      > Replaces the color of ink colored blocks which tagged team matches `<affectedTeam>` with the color specfied in `<color>`

Note: In situations when you can use `<affectedTeam>` you can also use `<affectedColor>`
