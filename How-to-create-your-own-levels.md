## Summary

nSnake's file format is very simple. It's a textual description of the map, with some metadata attached.

- All lines starting with `;` or `#` are comments and will be ignored
- Blank lines are also ignored
- Metadata is placed in a `key=value` fashion; blank spaces are ignored on both sides
- The level definition must be within `start` and `end` lines.

Also, make sure the file name ends with `.nsnake`, otherwise it won't get recognized by the game.

Let's see an example:

```
; This is a level file for the nSnake game

name    = A Fine Name
author  = Your Name
date    = Jul 22, 2014
comment = Anything to the end of the line

start
################################################################################
#                                                                              #
#                                                                              #
#                                                                              #
#                                                                              #
#          ########################           ######################           #
#          #                                                       #           #
#          #                                                       #           #
#          #                          #                            #           #
#                                     #                                        #
#@                                    #####                                    #
#                                         #                                    #
#          #                              #                        #           #
#          #                                                       #           #
#          #                                                       #           #
#          ########################           ######################           #
#                                                                              #
#                                                                              #
#                                                                              #
#                                                                              #
################################################################################
end
```

## The level definition

| character     | effect |
| ------------- | ------ |
| `#`           | A wall the player can collide |
| `@`           | Player's starting point. It will always start running to the right |
| anything else | Blank space, will be ignored |