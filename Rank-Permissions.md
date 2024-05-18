

Each rank can be given a set of command permissions and a set of message permissions. These define which commands a user of this rank can use and which message types the user can send, respectively.

Note that command permissions and message permissions have no bearing on the command or message type being enabled. The command and relay toggles have precedence over rank permissions, so a user cannot use a command if it is disabled, even if he has permission to use it.

The command permissions and their usage are shown below:

    Users - Permission to view the exact number of joined, left, and blacklisted users
    Upvote - Permission to upvote messages
    Downvote - Permission to downvote messages
    Promote - Permission to promote users to the same rank AND/OR lower ranks (Mutually exclusive with PromoteSame and PromoteLower)
    PromoteLower - Permission to promote users to lower ranks ONLY (Mutually exclusive with Promote and PromoteSame)
    PromoteSame - Permission to promote users to the same rank ONLY (Mutually exclusive with Promote and PromoteLower)
    Demote - Permission to demote users of lower rank
    Sign - Permission to sign a message with a username
    TSign - Permission to sign a message with a tripcode
    Reveal - Permission to privately reveal username to another user
    Spoiler - Permission to add or remove a spoiler from a media message
    Pin - Permission to pin a message to the chat
    Unpin - Permission to unpin the most recent message
    Ranksay - Permission to sign a message with rank name (Mutually exclusive with RanksayLower)
    RanksayLower - Permission to sign a message with rank name OR name of a lower rank IF that rank can ranksay (Mutually exclusive with ranksay)
    Warn - Permission to warn a message and give the user a cooldown
    Delete - Permission to delete a message and give the user a cooldown
    Uncooldown - Permission to remove a cooldown from a user
    Remove - Permission to delete message without giving the user a cooldown
    Purge - Permission to delete all messages from recently blacklisted users
    Blacklist - Permission to ban a user from the chat
    Whitelist - Permission to invite a user to the chat (Applicable only if registration is closed)
    MotdSet - Permission to modify and set the MOTD/rules
    RankedInfo - Permission to get info (OID, karma, cooldown duration) of a another user

Most of the message permissions are self explanatory. Of note: the MediaGroup permission allows users of that rank to send albums, the VideoNote permission allows users of that rank to send round voice/video messages, and the Dice, Dart, Basketball, etc permission allows users of that rank to send luck type animated emojis.
