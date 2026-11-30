START

// Assume current_room, rooms dictionary (with 'item' keys), and inventory list are initialized
// Example room entry: 'Grand Hall': {'South': 'Foyer', ..., 'item': 'Silver Lantern'}

WHILE game_active IS True:
    // Display current status and room item if present
    OUTPUT "You are in the " + current_room
    OUTPUT "Inventory: " + inventory
    IF 'item' IS IN rooms[current_room]:
        OUTPUT "You see a " + rooms[current_room]['item']
    END IF
    OUTPUT "----------------------"

    // Prompt player for command
    OUTPUT "Enter your command (e.g., 'get [Item Name]'):"
    INPUT user_command
    SPLIT user_command into action and requested_item (e.g., action = 'get', requested_item = 'Silver Lantern')

    // Validate command type
    IF action == 'get':
        // Check if the current room has an item and if it matches the player's input
        IF 'item' IS IN rooms[current_room] AND requested_item == rooms[current_room]['item']:
            // Check that the item is not already in the player's inventory
            IF requested_item IS NOT IN inventory:
                APPEND requested_item TO inventory
                REMOVE 'item' FROM rooms[current_room]
                OUTPUT requested_item + " has been added to your inventory!"
            ELSE:
                OUTPUT "You already collected that item."
            END IF
        ELSE:
            // Item does not exist in the current room or player mistyped the item name
            OUTPUT "Can't get " + requested_item + "! That item is not in this room."
        END IF
    ELSE:
        // Invalid command keyword
        OUTPUT "Invalid command! Please enter 'get [Item Name]'."
    END IF
END WHILE

END
