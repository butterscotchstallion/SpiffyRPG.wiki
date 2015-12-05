## What is SpiffyRPG?
SpiffyRPG is a [MUD](https://en.wikipedia.org/wiki/MUD) that takes place on [IRC](https://en.wikipedia.org/wiki/Internet_Relay_Chat). Users play the game by interacting with a bot in the IRC channel and other players.

## Note
- This game is currently in *alpha* development status. This documentation may not always be up to date, and many things will not work as expected. Please bear with us while we create something awesome, and feel free to provide feedback! Your feedback helps us make a better game.

## Joining the channel
- `#SpiffyRPG` is on `chat.freenode.net`
- Join `#SpiffyRPG-dev` if you have questions, comments, or suggestions. You can also see updates to the project there.

## Quick Start
1. You need to be [registered with NickServ on freenode](https://freenode.net/faq.shtml#nicksetup) to talk to the bot. Don't forget to check your email for the confirmation. (View instructions for registering with NickServ on freenode](https://freenode.net/faq.shtml#nicksetup)
2. Register a user with the bot by issuing this command: `/query SpiffyRPG register`
3. Choose your class: `!class`
4. Please take a moment to review [the rules](https://github.com/butterscotchstallion/SpiffyRPG/wiki/Rules)
5. Check out the rest of the wiki!

## Basic Commands

### !class
- Select your class. You must select your class before you can participate in the game.

### !i
- Show information about yourself or someone else

### !look
- Look around the dungeon for monsters. Each monster has a unique name that you can target using the next command.

### ![rock|paper|scissors|lizard|spock] <target>
- Attack a monster in the dungeon using the specified weapon type. As a player, you start with a `rock`. [Read more about the Battle System](https://github.com/butterscotchstallion/SpiffyRPG/wiki/Battle-System)

### !inspect [unit]
- Shows information about a unit. 

### !seance
- Attempt to communicate with the dead

# Tips and Tricks

## Notices
- The bot uses notices to communicate. Some clients send notices to the status window, or somewhere else. You can ensure the notices will always appear in the same place by opening a query with the bot. You can do so by issuing this command: `/query SpiffyRPG`

## These highlights are annoying. Help!
Below are instructions for disabling highlights

### Weechat
- `/script install autosetbuffer.pl` - This script will allow you to persist buffer property changes
- /autosetbuffer add irc.freenode.#spiffyrpg highlight_words "-"

