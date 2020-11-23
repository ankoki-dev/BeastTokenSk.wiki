# What is BeastTokenSk?  
  
BeastTokenSk is a Skript addon which can be used to use methods from BeastTokens in Skript. Skript is a plugin that can be used to edit your server without having to go through the struggle of making a plugin, or paying someone to do it for you. They can be found at github.com/SkriptLang/Skript/releases. Here is an example of what you can do with BeastTokenSk.
```
on block token drop:
	send "&2&m================&2Block Token Drop Event&2&m================"
	send "&bevent-player: &c%event-player%"
	send "&cevent-world: &b%event-world%"
	send "&bevent-location: &c%event-location%"
	send "&cevent-block: &b%event-block%"
	send "&bevent-tokens: &c%event-tokens%"
	send "&cevent-multiplier: &b%event-multiplier%"
	cancel event
	send "&bcancelled: true"
	send "&cevent-player's tokens: &b%event-player's tokens%"
	set player's tokens to (event-player's tokens * 2)
	send "&bevent-player's tokens * 2: &b%event-player's tokens%"
```
This has been made possible due to the BeastTokensAPI, which can be found at github.com/MrAxeTV/BeastTokensAPI, and updates for this plugin will be made accordingly, and more features being added to it as often as possible.
# Support
If support is needed, I am glad to help.  
Please join the discord at discord.com/invite/aCDNj8s, and I will be happy to help!  
Alternatively, feel free to send me a private DM at Ankoki#0001