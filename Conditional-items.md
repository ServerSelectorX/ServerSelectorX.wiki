Please note that conditional items are new in version 3, which is currently unreleased. Ignore this wiki page if you are using v2.x.x.

Conditional items are best explained by an example:

```yaml
item:
  # --- common options are set here
  
  # Use placeholders from the 'survival' server
  server-name: survival
  # Set item title to 'Survival' in red color
  title: "Survival"
  # Set item description
  lore:
    - "This is a server where you can play Minecraft in the 'survival' game mode."
    - "Click this item to join."
  # Configure what happens when the item is clicked
  actions:
    - 'message:Sending you to the survival server...'
    - 'server:survival'
    - 'close'
  
  # --- in a conditional section, you can overwrite options that are set above
  conditional:
    # First condition - check whether the server is online (this uses the server-name option we defined above)
    - type: server-online
      # Invert the condition, so this will match when the server is NOT online
      invert-conditions: true
      # Change the item name to a red color
      title: '&cSurvival'
      # Change what happens when the item is clicked
      actions:
        - 'message:Sorry, the server is offline'

    # Next condition - check whether the server is full
    - type: server-placeholder
      # We want to check the "online" placeholder
      placeholder-name: online
      # Are there more than 50 players online?
      placeholder-value: 50
      placeholder-comparison: more
      # Don't let the player join
      actions:
        - 'message:Sorry, the server is full'
```
      