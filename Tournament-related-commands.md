You can now create your own tournaments in your server using the bot. The supported tournament types are Single elimination, Double elimination and Swiss. The tournaments will be hosted on [Challonge](https://challonge.com/) and you just need to setup a tournament using `.tournament setup` command and the bot will take care of setting and updating brackets.

Once the tournament starts, to compete with your opponents use the `.round` command to challenge them. The result of this round will be counted in the tournament. In case of draws, the result is not counted and the match has to be played again.

# Commands:

* `.tournament setup <type> <name>`: Setup a tournament. type refers to an integer from 0 to 2 (0: single elimination, 1: double elimination, 2: swiss) and name refers to the name of the tournament (alpha-numeric only). This command can be used by users with admin privileges only. 

* `.tournament begin`: Start the tournament. The first time this command is used, the tournaments is setup on [Challonge](https://challonge.com/) and brackets are setup. You will now be able to make predictions on each match. Once everyone has made their predictions, use this command **again** and the tournament will officially begin.

* `.tournament register`: Register for the tournament.

* `.tournament unregister`: Unregister for the tournament.

* `.tournament _unregister <cf_handle>`: Forcefully unregister someone from the tournament. (Admin only)

* `.tournament registrants`: View the list of users who have registered for the tournament.

* `.tournament matches`: View the tournament matches.

* `.tournament forcewin <cf_handle>`: Grant victory to a user without them competing in the match. (Admin only)

* `.tournament match_invalidate <match_number>`: Invalidate the results of a match. Match number can be accessed from challonge page of the tournament. Doing this will also invalidate the results of the matches whose result was dependent on this match. (Admin only)

* `.tournament recent`: View list of recent tournaments in the server.

* `.tournament delete`: Delete the tournament. (Admin only)

* `.tournament info`: Get basic information about the tournament.

* `.tournament faq`: View FAQs 






 

 