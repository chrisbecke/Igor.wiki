### Command.Achievement.Watch
Watches an achievement, possibly unwatching another item if the player is already watching the maximum item count. Permitted only on unfinished achievements.
 
    Command.Achievement.Watch(achievement, flag)   -- achievement, boolean
#### Parameters:
**achievement** - The achievement to be affected.  
**flag** - The new watch status.  

### Command.Auction.Analyze
Requests auction statistics from the server. The results will be sent to Event.Auction.Statistics. This command is throttled by the "auctionanalyze" throttle type, proportional to the number of days requested.
 
    Command.Auction.Analyze(itemtype, begin, end)   -- itemtype, number, number
    Command.Auction.Analyze(itemtype, begin, end, callback)   -- itemtype, number, number, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.  
**end** - UNIX timestamp to end analysis at.  
**begin** - UNIX timestamp to begin analysis at.  
**itemtype** - Item type to analyze.  

#### Restrictions:
Permitted only with the 'auction' interaction active.
### Command.Auction.Bid
Bids or buys out an auction.
 
    Command.Auction.Bid(auction, bid)   -- auction, number
    Command.Auction.Bid(auction, bid, quantity)   -- auction, number, number
    Command.Auction.Bid(auction, bid, callback)   -- auction, number, callbackfunction
    Command.Auction.Bid(auction, bid, quantity, callback)   -- auction, number, number, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**bid** - The amount to bid. To place a buyout, simply bid the buyout value.
**auction** - The auction to be targeted.
**quantity** - How many items to purchase. If omitted, defaults to the entire auction quantity.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'auction' interaction active.
### Command.Auction.Cancel
Cancels an auction.
 
    Command.Auction.Cancel(auction)   -- auction
    Command.Auction.Cancel(auction, callback)   -- auction, callbackfunction
#### Parameters:
**auction** - The auction to be targeted.
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'auction' interaction active.
### Command.Auction.Fulfill
Fulfills an existing buy order.
 
    Command.Auction.Fulfill(auction, item, quantity)   -- auction, item, number
    Command.Auction.Fulfill(auction, item, quantity, callback)   -- auction, item, number, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**item** - The ID of the item to be taken.
**auction** - The auction to be targeted.
**quantity** - Stack size to fulfill.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'auction' interaction active.
### Command.Auction.Order
Posts a new buy order.
 
    Command.Auction.Order(itemtype, quantity, time, buyout)   -- itemtype, number, number, number
    Command.Auction.Order(itemtype, quantity, time, buyout, callback)   -- itemtype, number, number, number, callbackfunction
#### Parameters:
**buyout** - The total buyout for the new auction, in silver. Must be evenly divisible by quantity.
**itemtype** - The item type to be ordered.
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**time** - The duration that the order should last, in hours. Valid values are limited to 12, 24, and 48.
**quantity** - The number of items to be ordered.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'auction' interaction active.
### Command.Auction.Post
Posts a new auction.
 
    Command.Auction.Post(item, time, bid, buyout)   -- item, number, number/nil, number/nil
    Command.Auction.Post(item, time, bid, buyout, partial)   -- item, number, number/nil, number/nil, boolean
    Command.Auction.Post(item, time, bid, buyout, callback)   -- item, number, number/nil, number/nil, callbackfunction
    Command.Auction.Post(item, time, bid, buyout, partial, callback)   -- item, number, number/nil, number/nil, boolean, callbackfunction
#### Parameters:
**buyout** - The buyout for the new auction, in silver. nil if no buyout is desired.
**time** - The duration that the auction should last, in hours. Valid values are limited to 12, 24, and 48.
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**item** - The ID of the item to be auctioned.
**partial** - Whether partial buyouts should be permitted. Must be "false" if a buyout is not provided or if a bid is provided that is different from the buyout. If this parameter is omitted, will default to "true" when possible, or "false" otherwise. 
**bid** - The minimum bid for the new auction, in silver. nil if no bid is desired.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'auction' interaction active.
### Command.Auction.Scan
Requests an auction house scan. For type "search", if "index" is omitted then this function will error if the "auctionfullscan" queue is not ready. Type "search" with "index" will throttle on the "auction" command queue. Other types throttle on the "global" command queue.
 
    Command.Auction.Scan(parameters)   -- table
#### Parameters:
**parameters** - Table containing data about the requested scan.
				type: Type of scan to perform. One of "bids", "buy", "mine", "orders", or "search".
				If type is "bids", "mine", or "orders", no other parameters are allowed.
				If type is "search":
					category: Category to search for. Same as the "category" member returned by Inspect.Item.Detail(). Optional.
					index: Numeric item index to start the scan at. If provided, the auction scan will return the first 50 items immediately following this index.
					levelMax: Maximum level the item must require. Optional.
					levelMin: Minimum level the item must require. Optional.
					priceMax: Maximum price of the item. Optional.
					priceMin: Minimum price of the item. Optional.
					rarity: The minimum rarity to search for. Same as the "rarity" member returned by Inspect.Item.Detail(). Optional.
					role: The role that the item must be compatible with. One of "mage", "rogue", "cleric", "warrior", or "primalist". Optional.
					statType: Which stat to filter based on. One of "armor", "block", "critPower", "critSpell", "dexterity", "dodge", "endurance", "health", "hit", "intelligence", "mana", "powerAttack", "powerSpell", "resistAir", "resistDeath", "resistEarth", "resistFire", "resistLife", "resistWater", "strength", or "wisdom". Optional. If provided, statMin and statMax must also be provided.
					statMax: Maximum allowed value for the filter stat. Optional. If provided, statType and statMin must also be provided.
					statMin: Minimum allowed value for the filter stat. Optional. If provided, statType and statMax must also be provided.
					sort: Which column the requested items should be sorted based on. One of "rarity", "name", "level", "time", "seller", "pricePerUnit", "bid", "buyout", "stack". Optional.
					sortOrder: What order to sort in. One of "ascending" or "descending". Optional.
					text: A string to search for in the item name. Optional.
					type: Type of scan to perform. One of "search", "buy", "mine", or "bids". If "mine" or "bids", must be the only member in the table.
				If type is "buy":
					category: Category to search for. Same as the "category" member returned by Inspect.Item.Detail(). Optional.
					text: A string to search for in the item name. Optional.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
Permitted only with the 'auction' interaction active.
self.hardwareevent=true (boolean)
### Command.Buff.Cancel
Cancels a buff on the player. Not all buffs are cancelable.
 
    Command.Buff.Cancel(buff)   -- buff
#### Parameters:
**buff** - The ID of the buff to cancel.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Buff.Describe
Requests a detailed description for a given buff.
 
    Command.Buff.Describe(unit, buff)   -- unit, buff
#### Parameters:
**buff** - The ID of the buff to describe.
**unit** - The ID of the unit that the buff is on.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Console.Display
Prints a line of text in a console window of your choice. Note that the line length is limited, including HTML tags.
 
    Command.Console.Display(console, suppressPrefix, text, html)   -- console, boolean, string, boolean
#### Parameters:
**suppressPrefix** - Suppress the automatic addon shortname prefix.
**html** - Enables HTML mode. In HTML mode, a limited number of formatting tags are available: &lt;u>, &lt;font color="#rrggbb">, and &lt;a lua="print('This is a lua script.')">.
**console** - The console to display text into. May be "general", "combat", or a console ID.
**text** - The text to be printed.
### Command.CopyToClipboard
Copies text to clipboard
 
    Command.CopyToClipboard(text)   -- string
#### Parameters:
**text** - The new text for the element.
### Command.Cursor
Changes the contents of the cursor. Ability cursors may be set only if the environment is not in secure mode.
 
    Command.Cursor(hold)   -- variant
#### Parameters:
**hold** - The new cursor. Currently accepts ability, item, itemtype, or non-empty non-wildcard slot IDs. Pass nil to clear the cursor.
### Command.Dimension.Layout.Pickup
Pick up the specified dimension item from the world to your inventory.
 
    Command.Dimension.Layout.Pickup(dimensionItem)   -- dimensionitem
#### Parameters:
**dimensionItem** - The ID of the dimension item to operate on.
### Command.Dimension.Layout.Place
Places the item (dimension or inventory) in your current dimension and modifies the details specified by the values parameter.
 
    Command.Dimension.Layout.Place(item, values)   -- item, table
    Command.Dimension.Layout.Place(dimensionItem, values)   -- dimensionitem, table
#### Parameters:
**item** - The inventory item to operate on.
**values** - Table containing data to set on the dimension item. All parameters are optional and will default to current or default values.
				coordX: The X coordinate of the item.
				coordY: The Y coordinate of the item.
				coordZ: The Z coordinate of the item.
				pitch: The pitch rotation of the item.
				roll: The roll rotation of the item.
				scale: The scale of the item.
				yaw: The yaw rotation of the item.
**dimensionItem** - The ID of the dimension item to operate on.
### Command.Dimension.Layout.Select
Selects or deselects the specified dimension item.
 
    Command.Dimension.Layout.Select(dimensionItem, selected)   -- dimensionitem, boolean
#### Parameters:
**selected** - Indicates if the dimension item should be selected or deselected.
**dimensionItem** - The ID of the dimension item to operate on.
### Command.Event.Attach
Attaches an event handler to an event.
 
    Command.Event.Attach(event, handler, label)   -- eventGlobal, function, string
    Command.Event.Attach(event, handler, label, priority)   -- eventGlobal, function, string, number
#### Parameters:
**handler** - A global event handler function. This will be called when the event fires. The first parameter will be the standard global event handle, any other parameters will follow that.
**priority** - Priority of the event handler. Higher numbers trigger first.
**label** - Human-readable label used to identify the handler in error reports, performance reports, and for later detaching.
**event** - A global event handle, usually pulled out of the "Event." hierarchy.
### Command.Event.Detach
Detaches an event handler from an event. Any parameter can be 'nil', and this is interpreted as a wildcard. If multiple events match the constraints, only one will be detached.
 
    Command.Event.Detach(event, handler)   -- eventGlobal, function/nil
    Command.Event.Detach(event, handler, label)   -- eventGlobal, function/nil, string/nil
    Command.Event.Detach(event, handler, label, priority)   -- eventGlobal, function/nil, string/nil, number/nil
    Command.Event.Detach(event, handler, label, priority, owner)   -- eventGlobal, function/nil, string/nil, number/nil, string/nil
#### Parameters:
**owner** - Owner to search for.
**label** - Human-readable label used to identify the handler in error reports, performance reports, and for later detaching.
**event** - A global event handle, usually pulled out of the "Event." hierarchy.
**handler** - A global event handler function. This will be called when the event fires. The first parameter will be the standard global event handle, any other parameters will follow that.
**priority** - Priority of the event handler. Higher numbers trigger first.
### Command.Fragment.Recycle
Recycle planar fragments from your inventory.
 
    Command.Fragment.Recycle(item)   -- item
    Command.Fragment.Recycle(items)   -- table
#### Parameters:
**items** - A table containing a list of the items to be taken.
**item** - The ID of the item to be taken.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Bank.Deposit
Deposits money into the guild bank.
 
    Command.Guild.Bank.Deposit(coin)   -- number
    Command.Guild.Bank.Deposit(coin, callback)   -- number, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**coin** - The string "coin", used as a value to request the player's money.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'guildbank' interaction active.
### Command.Guild.Bank.Purchase
Purchases a new guild bank vault.
 
    Command.Guild.Bank.Purchase()   -- void
    Command.Guild.Bank.Purchase(callback)   -- callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'guildbank' interaction active.
### Command.Guild.Bank.Withdraw
Withdraws money from the guild bank.
 
    Command.Guild.Bank.Withdraw(coin)   -- number
    Command.Guild.Bank.Withdraw(coin, callback)   -- number, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**coin** - The string "coin", used as a value to request the player's money.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'guildbank' interaction active.
### Command.Guild.Log.Request
Requests a guild log event.
 
    Command.Guild.Log.Request()   -- void
    Command.Guild.Log.Request(callback)   -- callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
self.throttleBulk=true (boolean)
### Command.Guild.Motd
Changes the guild's Message of the Day.
 
    Command.Guild.Motd(motd)   -- string
    Command.Guild.Motd(motd, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**motd** - The new Message of the Day.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Roster.Demote
Demotes a guildmember by one rank.
 
    Command.Guild.Roster.Demote(member)   -- string
    Command.Guild.Roster.Demote(member, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**member** - The guildmember to target.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Roster.Kick
Kicks a guildmember from the guild.
 
    Command.Guild.Roster.Kick(member)   -- string
    Command.Guild.Roster.Kick(member, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**member** - The guildmember to target.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Roster.Note
Changes your guild note.
 
    Command.Guild.Roster.Note(note)   -- string
    Command.Guild.Roster.Note(note, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**note** - The new note.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Roster.NoteOfficer
Changes a guildmember's officer note.
 
    Command.Guild.Roster.NoteOfficer(member, note)   -- string, string
    Command.Guild.Roster.NoteOfficer(member, note, callback)   -- string, string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**member** - The guildmember to target.
**note** - The new note.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Roster.Promote
Promotes a guildmember by one rank.
 
    Command.Guild.Roster.Promote(member)   -- string
    Command.Guild.Roster.Promote(member, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**member** - The guildmember to target.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Wall.Delete
Deletes an entry from the guild wall.
 
    Command.Guild.Wall.Delete(wall)   -- guildwall
    Command.Guild.Wall.Delete(wall, callback)   -- guildwall, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**wall** - The ID of the target wall post.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Wall.Post
Posts an entry to the guild wall.
 
    Command.Guild.Wall.Post(post)   -- string
    Command.Guild.Wall.Post(post, callback)   -- string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**post** - The item to post.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Guild.Wall.Request
Requests a guild wall event.
 
    Command.Guild.Wall.Request()   -- void
    Command.Guild.Wall.Request(callback)   -- callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
self.throttleBulk=true (boolean)
### Command.Item.Destroy
Destroys an item. Be careful: this really does destroy an item. There is no confirmation dialog and the process is irreversible. This cannot destroy items directly out of the guild bank.
 
    Command.Item.Destroy(target)   -- item
#### Parameters:
**target** - The item ID of the item to destroy.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'item' interaction active.
### Command.Item.Mount.Use
Uses a collected mount.
 
    Command.Item.Mount.Use(mount)   -- item
#### Parameters:
**mount** - The item ID of the collected mount to use.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
self.hardwareevent=true (boolean)
### Command.Item.Move
Moves an item from one location to another. This cannot move items directly between equipment, wardrobe, or guild bank - you'll have to stop off in the inventory first.
 
    Command.Item.Move(source, destination)   -- item, slot
    Command.Item.Move(source, destination)   -- slot, slot
#### Parameters:
**destination** - The location to move the item. May attempt to stack or swap if there is already an item here.
**source** - The item to move. Must be a slot specifier that refers to an actual item.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'item' interaction active.
### Command.Item.Split
Splits a number of items off a stack.
 
    Command.Item.Split(source, stack)   -- item, number
    Command.Item.Split(source, stack)   -- slot, number
#### Parameters:
**source** - The item to split. May be a slot specifier or an item ID.
**stack** - The number of items to move into the new stack. Must be a positive integer.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'item' interaction active.
### Command.Item.Standard.Drag
Behaves in the same way that the addon system does when an inventory icon is dragged.
 
    Command.Item.Standard.Drag(target)   -- slot
    Command.Item.Standard.Drag(target)   -- item
#### Parameters:
**target** - The item or slot to be targeted.
#### Restrictions:
Permitted only with the 'item' interaction active.
### Command.Item.Standard.Drop
Behaves in the same way that the addon system does when an inventory icon is dropped.
 
    Command.Item.Standard.Drop(target)   -- slot
    Command.Item.Standard.Drop(target)   -- item
#### Parameters:
**target** - The item or slot to be targeted.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
Permitted only with the 'item' interaction active.
self.hardwareevent=true (boolean)
### Command.Item.Standard.Left
Behaves in the same way that the addon system does when an inventory icon is left-clicked.
 
    Command.Item.Standard.Left(target)   -- slot
    Command.Item.Standard.Left(target)   -- item
#### Parameters:
**target** - The item or slot to be targeted.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
Permitted only with the 'item' interaction active.
self.hardwareevent=true (boolean)
### Command.Item.Standard.Right
Behaves in the same way that the addon system does when an inventory icon is right-clicked.
 
    Command.Item.Standard.Right(target)   -- slot
    Command.Item.Standard.Right(target)   -- item
#### Parameters:
**target** - The item or slot to be targeted.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
Permitted only with the 'item' interaction active.
self.hardwareevent=true (boolean)
### Command.Mail.Delete
Deletes a mail.
 
    Command.Mail.Delete(mail)   -- mail
    Command.Mail.Delete(mail, callback)   -- mail, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
### Command.Mail.Open
Opens a mail, retrieving detailed information for it.
 
    Command.Mail.Open(mail)   -- mail
    Command.Mail.Open(mail, callback)   -- mail, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
### Command.Mail.Pay
Pays the COD fee on a mail.
 
    Command.Mail.Pay(mail)   -- mail
    Command.Mail.Pay(mail, callback)   -- mail, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
### Command.Mail.Return
Returns a mail to its sender.
 
    Command.Mail.Return(mail)   -- mail
    Command.Mail.Return(mail, callback)   -- mail, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
### Command.Mail.Send
Sends mail.
 
    Command.Mail.Send(mail)   -- table
    Command.Mail.Send(mail, callback)   -- table, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - Table containing data about the mail to send.
				to: The name of the player to send mail to. Required.
				subject: The mail's subject. Required.
				body: The mail's body.
				cod: The money required for the recipient to remove attachments. Mutually exclusive with "coin", requires non-empty "attachments".
				coin: The amount of money attached to this message. Mutually exclusive with "cod".
				attachments: A table listing the item IDs of the items you wish to attach. Maximum of 6.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
Permitted only with the 'mail' interaction active.
self.hardwareevent=true (boolean)
### Command.Mail.Spam
Marks mail as spam.
 
    Command.Mail.Spam(mail)   -- mail
    Command.Mail.Spam(mail, callback)   -- mail, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
### Command.Mail.Take
Takes an attached item from mail.
 
    Command.Mail.Take(mail, item)   -- mail, item
    Command.Mail.Take(mail, items)   -- mail, table
    Command.Mail.Take(mail, item, callback)   -- mail, item, callbackfunction
    Command.Mail.Take(mail, items, callback)   -- mail, table, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**item** - The ID of the item to be taken.
**items** - A table containing a list of the items to be taken.
**mail** - The ID of the mail to be targeted.
#### Restrictions:
This function is subject to the "global" command queue.
Permitted only with the 'mail' interaction active.
m] has successfully crafted [Carmintium Lariat]!
### Command.Map.Monitor
Controls the state of the map monitor flag. When enabled, mainmap data will be received, updating every sixty seconds. When disabled, mainmap data will be received only when the built-in map window is open.
 
    Command.Map.Monitor(monitor)   -- boolean
#### Parameters:
**monitor** - The new state of the map monitor flag.
### Command.Map.Waypoint.Clear
Clears the player's current waypoint.
 
    Command.Map.Waypoint.Clear()   -- void
### Command.Map.Waypoint.Set
Sets the player's waypoint.
 
    Command.Map.Waypoint.Set(x, z)   -- number, number
#### Parameters:
**z** - The z coordinate of the waypoint.
**x** - The x coordinate of the waypoint.
### Command.Message.Accept
Sets the environment to accept a given type and identifier of message. Parameters can be replaced with "nil" to act as a wildcard.
 
    Command.Message.Accept(type, identifier)   -- string/nil, string/nil
#### Parameters:
**identifier** - The identifier type of the message. Used for the receiver to filter accepted messages via the Command.Message.Accept() function. Must be at least three characters long.
**type** - The type of message. Valid types include "tell", "channel", "guild", "officer", "party", "raid", "say", "yell", "send".
### Command.Message.Broadcast
Broadcast an unreliable addon message to some number of targets. This message will be dropped silently if the targets do not have the available bandwidth to receive it. The callback will respond with failure only if the message's target is invalid. "tell" messages are subject to the same restrictions as Command.Message.Send(). This command is throttled by the "message" throttle type.
 
    Command.Message.Broadcast(type, target, identifier, data)   -- string, string/nil, string, string
    Command.Message.Broadcast(type, target, identifier, data, callback)   -- string, string/nil, string, string, callbackfunction
#### Parameters:
**target** - The target of this message. Required for "channel" or "tell" message types, must be nil otherwise.
**data** - The data to send. This parameter is binary-safe.
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**type** - The type of message to send. Valid types include "tell", "channel", "guild", "officer", "party", "raid", "say", "yell".
**identifier** - The identifier type of the message. Used for the receiver to filter accepted messages via the Command.Message.Accept() function. Must be at least three characters long.
### Command.Message.Reject
Sets the environment to reject a given type and identifier of message. Directly cancels out single calls to Command.Message.Accept.
 
    Command.Message.Reject(type, identifier)   -- string/nil, string/nil
#### Parameters:
**identifier** - The identifier type of the message. Used for the receiver to filter accepted messages via the Command.Message.Accept() function. Must be at least three characters long.
**type** - The type of message. Valid types include "tell", "channel", "guild", "officer", "party", "raid", "say", "yell", "send".
### Command.Message.Send
Send an reliable addon message to a single target.  The callback will respond with success only once the server has accepted the message for processing and queueing. Failure may occur if the target is invalid or if the target's receive queue is full. Messages may be sent only to players that are nearby, in your guild, in your party or raid, or that have sent you a message or tell during this session. This command is throttled by the "message" throttle type.
 
    Command.Message.Send(target, identifier, data, callback)   -- string, string, string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**target** - The name of the player to send the message to.
**data** - The data to send. This parameter is binary-safe.
**identifier** - The identifier type of the message. Used for the receiver to filter accepted messages via the Command.Message.Accept() function. Must be at least three characters long.
### Command.Minion.Claim
Claims an award from a minion adventure in "finished" mode.
 
    Command.Minion.Claim(adventure)   -- minionadventure
#### Parameters:
**adventure** - The minion adventure to be affected.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
self.hardwareevent=true (boolean)
### Command.Minion.Hurry
Hurry a minion adventure in "working" mode.
 
    Command.Minion.Hurry(adventure, currency)   -- minionadventure, string
#### Parameters:
**currency** - The currency to use for this command. May be any of "none", "aventurine", or "credit".
**adventure** - The minion adventure to be affected.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Minion.Send
Send a minion on an adventure.
 
    Command.Minion.Send(minion, adventure)   -- minionminion, minionadventure
    Command.Minion.Send(minion, adventure, currency)   -- minionminion, minionadventure, string
#### Parameters:
**currency** - The currency to use for this command. May be any of "none", "aventurine", or "credit".
**adventure** - The minion adventure to be affected.
**minion** - The minion to be affected.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
self.hardwareevent=true (boolean)
### Command.Minion.Shuffle
Shuffle an adventure for a new option.
 
    Command.Minion.Shuffle(adventure, currency)   -- minionadventure, string
#### Parameters:
**currency** - The currency to use for this command. May be any of "none", "aventurine", or "credit".
**adventure** - The minion adventure to be affected.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Minion.Unlock
Unlock another minion adventure slot.
 
    Command.Minion.Unlock()   -- void
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
self.hardwareevent=true (boolean)
### Command.Quest.Abandon
Abandons the given quest. Permitted only on personal quests.
 
    Command.Quest.Abandon(quest)   -- quest
#### Parameters:
**quest** - The quest to be affected.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Quest.Share
Shares the given quest. Permitted only on personal quests.
 
    Command.Quest.Share(quest)   -- quest
#### Parameters:
**quest** - The quest to be affected.
#### Restrictions:
This function consumes a hardware event to function. Hardware events include Event.UI.Input.Mouse.*.Down, Event.UI.Input.Mouse.*.Up, and Event.UI.Input.Mouse.Wheel.*.
self.hardwareevent=true (boolean)
### Command.Quest.Track
Tracks the current quest, un-tracking any other quest that may be tracked. Pass in "nil" to cancel all tracking. Permitted only on personal quests.
 
    Command.Quest.Track(quest)   -- quest
    Command.Quest.Track(nil)   -- nil
#### Parameters:
**quest** - The quest to be affected.
**nil** - The value "nil".
### Command.Quest.Watch
Watches a quest, possibly unwatching another item if the player is already watching the maximum item count. Permitted only on personal quests.
 
    Command.Quest.Watch(quest, flag)   -- quest, boolean
#### Parameters:
**quest** - The quest to be affected.
**flag** - The new watch status.
### Command.Queue.Handler
Sets the queue handler function. The queue handler function will be called when a Command.* function is called which relies on a queue for throttling and that queue is full. This function will be passed (queue, owner, func, ...). queue: The identifier of the queue that this function call will wait on. owner: The identifier of the addon that made the function call. func: The function call that has been queued. ...: The argument list that must be passed to func.
 
    Command.Queue.Handler(handler)   -- function
#### Parameters:
**handler** - The new queue handler.
### Command.Slash.Register
Registers a new chat slash command, inserts a new event handle into the Event.Slash hierarchy, and returns that handle. If called multiple times with the same slash command, will return the same handle each time.
 
    eventTable = Command.Slash.Register(slashCommand)   -- table <- string
#### Parameters:
**slashCommand** - The name of the slash command to register.
#### Return Values:
**eventTable** - The event table for your slash command. nil if the slash command could not be registered (usually because it conflicts with a built-in slash command.) Will return the same event table if used twice to register the same slash command.
### Command.Social.Friend.Add
Adds a player to your friend list.
 
    Command.Social.Friend.Add(name)   -- string
#### Parameters:
**name** - The name of the friend.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Social.Friend.Note
Changes a friend's personal note.
 
    Command.Social.Friend.Note(name, note)   -- string, string
#### Parameters:
**name** - The name of the friend.
**note** - The new personal note.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Social.Friend.Remove
Removes a player from your friend list.
 
    Command.Social.Friend.Remove(name)   -- string
#### Parameters:
**name** - The name of the friend.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Social.Ignore.Add
Adds an player to your ignore list.
 
    Command.Social.Ignore.Add(name)   -- string
#### Parameters:
**name** - The name of the ignored player.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Social.Ignore.Note
Changes an ignored player's personal note.
 
    Command.Social.Ignore.Note(name, note)   -- string, string
#### Parameters:
**name** - The name of the ignored player.
**note** - The new personal note.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Social.Ignore.Remove
Removes a player from your ignore list.
 
    Command.Social.Ignore.Remove(name)   -- string
#### Parameters:
**name** - The name of the ignored player.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Storage.Clear
Remove an element from a storage segment. If accessing guild storage, you will need write access to that element, as well as the Delete from Guild Addon Storage permission. This command is throttled by the "storage" throttle type.
 
    Command.Storage.Clear(segment, identifier, callback)   -- string, string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**identifier** - The identifier of the storage bucket. Must be at least three characters long.
**segment** - The storage segment to access. "player" will access the target's per-player storage, "guild" will access the target's guild's per-guild storage. If this function has no target parameter, then the player will be targeted.
### Command.Storage.Get
Gets a specific element from a target's storage. The result will be sent to Event.Storage.Get. This command is throttled by the "storage" throttle type on both the client and server.
 
    Command.Storage.Get(target, segment, identifier, callback)   -- string, string, string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**target** - The name of the player whose storage should be accessed. Will work only on players in your guild, players in your group, or players that the addon unit system is aware of.
**identifier** - The identifier of the storage bucket. Must be at least three characters long.
**segment** - The storage segment to access. "player" will access the target's per-player storage, "guild" will access the target's guild's per-guild storage. If this function has no target parameter, then the player will be targeted.
### Command.Storage.List
Lists the visible elements in a target's storage. The results will be sent to Event.Storage.List. This command is throttled by the "storage" throttle type.
 
    Command.Storage.List(target, segment, callback)   -- string, string, callbackfunction
#### Parameters:
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**target** - The name of the player whose storage should be accessed. Will work only on players in your guild, players in your group, or players that the addon unit system is aware of.
**segment** - The storage segment to access. "player" will access the target's per-player storage, "guild" will access the target's guild's per-guild storage. If this function has no target parameter, then the player will be targeted.
### Command.Storage.Set
Sets a storage element.  If accessing guild storage, you will need the Write to Guild Addon Storage permission. If replacing an existing element, you will also need write access to that element as well as the Delete from Guild Addon Storage permission. You cannot create an element that you cannot read, nor can you create an element with Officer write permissions if you are not an Officer. This command is throttled by the "storage" throttle type.
 
    Command.Storage.Set(segment, identifier, read, write, data, callback)   -- string, string, string, string, string, callbackfunction
#### Parameters:
**data** - The data to store. This parameter is binary-safe.
**write** - Write permissions for this element. If the segment is "player", this must be "private", as only you may modify your own storage. If the segment is "guild", this may be "guild" or "officer", where guild is changeable by guildmembers with the Delete from Guild Addon Storage permission, and officer is changeable by guildmembers with the Delete from Guild Addon Storage permission and the Officer Chat permission. The write permission must be "officer" if the read permission is "officer".
**callback** - A standard command callback, used for detecting success or failure. See the "callbackfunction" documentation for more details.
**read** - Read permissions for this element. If the segment is "player", this may be "public", "guild", or "private", where public is readable by anyone, guild is readable by your guildmembers only, and private is readable by the player only. If the segment is "guild", this may be "public", "guild", or "officer", where public is readable by anyone, guild is readable by guildmembers with the Listen permission, and officer is readable by guildmembers with the Officer Chat permission.
**identifier** - The identifier of the storage bucket. Must be at least three characters long.
**segment** - The storage segment to access. "player" will access the target's per-player storage, "guild" will access the target's guild's per-guild storage. If this function has no target parameter, then the player will be targeted.
### Command.System.Flash
Controls the flashing of the Rift taskbar icon.
 
    Command.System.Flash(flash)   -- boolean
#### Parameters:
**flash** - Whether the taskbar icon should flash or not.
### Command.System.Strict
Puts the environment into Strict mode. In Strict mode, deprecated functions and events will throw errors instead of functioning normally.
 
    Command.System.Strict()   -- void
### Command.System.Texture.Record
Begin recording Rift UI textures. The texture list will be transmitted via Event.System.Texture during the logout sequence. Note that this flag persists through character selection and cannot be disabled without restarting the client.
 
    Command.System.Texture.Record()   -- void
### Command.System.Watchdog.Quiet
Significantly increases the time required for the watchdog to generate warnings. Intended for bootup processes or similar long startup sequences that will not adversely affect the player experience. This function may not be called in combat.
 
    Command.System.Watchdog.Quiet()   -- void
### Command.Title.Prefix
Changes the player's prefix title.
 
    Command.Title.Prefix(title)   -- title
    Command.Title.Prefix(title)   -- nil
#### Parameters:
**title** - The ID of the new title to set, or "nil" for no title.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Title.Suffix
Changes the player's suffix title.
 
    Command.Title.Suffix(title)   -- title
    Command.Title.Suffix(title)   -- nil
#### Parameters:
**title** - The ID of the new title to set, or "nil" for no title.
#### Restrictions:
This function is subject to the "global" command queue.
### Command.Tooltip
Changes the displayed tooltip.
 
    Command.Tooltip(target)   -- variant
    Command.Tooltip(target, nil)   -- variant, nil
    Command.Tooltip(owner, buff)   -- unit, buff
#### Parameters:
**buff** - The ID of a buff for the new tooltip.
**nil** - Optional placeholder nil.
**target** - The new tooltip. Currently accepts ability, item, itemtype, or unit IDs. Pass nil to clear the tooltip.
**owner** - The ID of the owner of the buff.
### Command.UI.Error
Display the addon error dialog.
 
    Command.UI.Error(id)   -- error
#### Parameters:
**id** - The ID of the error to be displayed.
### Command.Unit.Menu
Creates a standard context menu targeted at the unit of choice.
 
    Command.Unit.Menu(target)   -- unit
#### Parameters:
**target** - The unit to generate a context menu for.
