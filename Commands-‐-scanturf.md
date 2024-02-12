`/scanturf` is a command that scans a region, calculates the percentage of inked blocks, calculates a winner, and displays the results in chat

## Syntax

- `/scanturf (<from> <to>|<stage>) [<target>]... `
  > Scans a (stage) region and displays result in chat **only to the executer** or to the targets specified in `[<target>]`
  
  - ` ... topDown`
    > Evaluates blocks from a top down/bird's eye view, ignoring any blocks that are under other blocks for the result
 
  - ` ... multiLayered`
    > Evaluates all blocks that have 2 blocks of air above them for the result

## Trivia

- The Turf Scanner item uses the Top-Down mode of scanning blocks and displays the results to every player, but you can shift and right click on the ground to use Multi-Layered mode