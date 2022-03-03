## A Quick Note
Unlike other city plugins, Civilized is centered around small groups of people achieving a common goal. Each city starts out with a configurable but by default only 3 player slots. You can purchase more slots through the shop to add more people. If you have a large group, you may need to split up depending on the server you play on.

While this may seem inconvenient, this is by design. It was in my vision for the plugin that this would be centered around small groups.

# Getting Started
Here are some useful commands for the early game, establishing a city and adding users:

`/city new <name>` - Creates a city with a specified name. It May cost money, depending on the configuration.

`/city invite <player>` - Invites another player to your town. Watch your city's player count while inviting others.

`/city deposit <amount>` - Deposits money into your city. You will need to do this in order to purchase claims and more player slots.

`/city withdraw <number>` - The opposite of depositing.

`/city claim` - Claims the chunk you are standing on. Make sure you have enough maximum claim chunks!

`/city promote <player>` - Promotes a player to City Officer, granting them more permissions within the town.

`/city shop` - Opens up a shop menu, where you can purchase additional claim chunks and/or player slots.

# City Management
With Civilized, you can configure whether PVP, fire spread, mob spawning, or explosions happen in your town. As a town Officer, you can change these with the following commands:

`/city toggle pvp <true/false>` - Sets whether PVP is allowed in claims. This applies to both the attacker and victim.

`/city toggle explosion <true/false>` - Sets whether explosions of any type can destroy blocks in claims.

`/city toggle fire <true/false>` - Sets whether fire will spread and destroy blocks in claims.

`/city toggle mobs <true/false>` - Sets whether monsters can spawn in claims. They can still enter claims, however!

Not providing a true/false option will instead toggle the setting.

# Plot Management
With Civilized, you can sell individual "plots", or chunks, in your city to residents or even non-residents. They can then use these plots for their own houses, or other buildings without interfering with the development of the rest of the town.

The "toggles" that you can apply for cities also apply to individual plots, and they directly override what the city's option is set to.

Here are some important Plot-related commands to know:

`/plot forsale <price>` - Puts a plot up for sale. Plots must be for sale before claiming. If the plot is not owned, the money will go into the city bank.

`/plot claim` - Claims the plot you are standing on. Will pay the owner/city money if a price is set.

`/plot toggle <option> <value>` - Toggles whether specific events can occur in a plot.

# Permission Management
Civilized permission management may be confusing at first, but it is quite intuitive.

There are various levels of "roles" that a player can have, depending on their rank in a city or nation, or if they have been trusted by a player. Each of these roles has a "weight" to them. Each role inherits all permissions of those below it. For example, if a permission is set to the `MEMBER` role, anybody that qualifies as a `MEMBER` (Weight `3`) or higher, such as an `OFFICER (6)` will be allowed to perform the action. If a player qualifies for a lower rank, such as `OUTSIDER (0)`, they will not be able to.

You can also manage permissions per-plot, but their behavior is slightly different. By default, all plots' permissions are set to `DEFAULT`. `DEFAULT` means that the plot will directly inherit the permissions of the city. With this, city Officers and Owners are always granted all permissions on plots within the city, except for the rare case when the City-wide permission is set to `OWNER`. These specific rules are meant to prevent those who claim plots to "lock out" city owners and administration from any plots.

Here is a list of permissions commands:

`/city perm break <role>` - Sets permissions for breaking blocks.

`/city perm place <role>` - Sets permissions for placing blocks.

`/city perm interact <role>` - Sets permissions for interacting with blocks and objects.

`/city perm use <role>` - Sets permissions for using items, such as bows or splash postions.

`/city perm all <role>` - Bulk editing for all permissions.

All of the above commands can be used with `/plot` as well, given that you own the plot.

A table of roles and their weights are shown below:

| Role           | Weight | Description                                                                       |
|----------------|--------|-----------------------------------------------------------------------------------|
| DEFAULT        | -      | Only assigned to plots, inherit city's permission.                                |
| OUTSIDER       | 0      | Players who do not reside in the city.                                            |
| ALLY           | 1      | Players who do not reside in the city, but are in an allied nation.               |
| NATION_MEMBER  | 2      | Players who are apart of the city's nation, and not apart of the city.            |
| MEMBER         | 3      | Players who are apart of the city.                                                |
| NATION_OFFICER | 4      | Players who are registered as Nation Officers in the city's nation.               |
| NATION_OWNER   | 5      | The player that owns the nation the city is apart of.                             |
| OFFICER        | 6      | Players who are listed as Officers in the City.                                   |
| TRUSTED        | 7      | Players who are specifically trusted by the plot owner using /civ trust <player>. |
| OWNER          | 8      | The player that owns the city.                                                    |


