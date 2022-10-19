Pf2ooler has many commands available. This page keeps a record of all of them in a tree-like structure. Commands you can actually run (terminal nodes) are in **`bold`**. Command options are in _`italic`_.

Note that _all_ commands have a `secret` option, which [hides the response](https://support.discord.com/hc/en-us/articles/1500000580222-Ephemeral-Messages-FAQ) from everyone else when set to 'Yes'.

# General commands

- **`/help`**\
  Displays some basic information about the bot, a quick-start guide to its use, and provides links to the support server.

- **`/donate`**\
  Displays a personal message from me about how to support the project 😊

- **`/license`**\
  Displays licenses and other legal information.

- **`/stats`**\
  Displays a count of each data-type that Pf2ooler has available, plus its version number, current uptime, and source data version.

# Dice-roll commands

- `/roll`\
  All dice-, card-, and randomness-related commands are in this group.
  > _`description`:_ All `/roll` commands let you include a description, which will be posted along with the result. Useful if you want a record of what the roll was for.

  - **`/roll dice`**\
    This is your general-purpose command to roll arbitrary dice. Should be fairly self-explanatory.
    > _`dice` (required):_ The [dice string](https://dice-roller.github.io/documentation/guide/notation/) you want to roll.\
    > _`count`:_ By default, the command rolls `dice` once. You can use this option to make it roll more.

  - **`/roll check`**\
    This command lets you roll checks as per Pathfinder 2e's rules. It's got slightly nicer formatting than `/roll dice`, so I recommend using it if you are making a check! Sending the command with no options just rolls a d20 with no modifiers (i.e. a flat check).
    > _`modifiers`:_ Enter any modifiers here. The string is assumed to start with a `+`, so you don't need to enter that yourself.\
    > _`dc`:_ If you enter a DC for the check, Pf2ooler will also display it and the degree of success.\
    > _`count`:_ By default, the command only makes one check. You can use this option to make it roll more.

  - **`/roll recovery`**\
    This is a shortcut for rolling a [recovery check](https://pf2oo.ls/quickreference#bookref-quick,3,recovery%20checks,0). The recovery DC is calculated automatically.
    > _`dying` (required):_ Your current dying value.\
    > _`toughness`:_ Set this to "Yes" if you have the [Toughness](https://pf2oo.ls/feats.html#toughness_crb) feat.\
    > _`defy_death`:_ Set this to "Yes" if you have the [Defy Death](https://pf2oo.ls/feats.html#defy%20death_loag) feat.\
    > _`mountains_stoutness`:_ Set this to "Yes" if you have the [Defy Death](https://pf2oo.ls/feats.html#mountain's%20stoutness_crb) feat.

  - **`/roll character`**\
    Rolls 4d6dl1 six times. Useful if you're using the [Rolling Ability Scores](https://pf2oo.ls/variantrules.html#rolling%20ability%20scores_crb) variant rule.

# Data-look-up commands

- `/lookup`\
  All the data-look-up commands are in this group.

  - **`/lookup ability`**