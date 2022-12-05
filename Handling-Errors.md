# Task 12: Handling Invalid Commands

If a user inputs an invalid command, it's necessary to provide feedback. 

### The Infrastructure Code: 

No code was necessary.

### The Backend Code:

```
# error message if invalid command is typed
@bot.event
async def on_command_error(ctx, error):
  if isinstance(error, commands.CommandNotFound):
    # Invalid command was typed
    await ctx.send("Not a Valid Command. Please try again. For assistance, type *help")
  if isinstance(error, commands.MissingRequiredArgument):
    # shouldn't be possible to get here, but just in case
    # In case user doesn't input enough arguments
    await ctx.send("Missing required argument. Please try again. For assistance, type *help")
```