START

// Connected to main game loop in move.pseudo using shared current_room, rooms, inventory, target, and game_active
WHILE game_active IS True:
    // Display player's current status and visible room item
    OUTPUT "You are in the " + current_room
    OUTPUT "Inventory: " + inventory
    IF 'item' IS IN rooms[current_room]:
        OUTPUT "You see a " + rooms[current_room]['item']
    END IF
    OUTPUT "----------------------"

    // Prompt player for command
    OUTPUT "Enter your command (e.g., 'go North' or 'get Silver Lantern'):"
    INPUT user_command
    SPLIT user_command at the first space into action and target (e.g., action = 'get', target = 'Silver Lantern')

    // Handle item collection commands and update shared inventory for the Crypt win check
    IF action == 'get':
        IF 'item' IS IN rooms[current_room] AND target == rooms[current_room]['item']:
            IF target IS NOT IN inventory:
                APPEND target TO inventory
                REMOVE 'item' FROM rooms[current_room]
                OUTPUT target + " has been added to your inventory!"
            ELSE:
                OUTPUT "You already collected that item."
            END IF
        ELSE:
            OUTPUT "Can't get " + target + "! That item is not in this room."
        END IF
    ELSE IF action == 'go':
        // Handled by movement branch in main loop
        PROCESS movement using target and current_room
    ELSE:
        OUTPUT "Invalid command! Please enter 'go [Direction]' or 'get [Item Name]'."
    END IF
END WHILE

END
