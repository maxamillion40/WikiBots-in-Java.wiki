Welcome to the WikiBots-in-Java wiki!

The Wiki bots project is a project designed to recreate all of the bot accounts on the [Scratch Wiki](http://wiki.scratch.mit.edu/wiki/Scratch_Wiki_Home). It was started by Scratcher maxcreate and has expanded to include Scratcher ErnieParke.

Here we will list the current state of each bot. This may or may not be up to date.

#GenericBot Todo List
Add support for accessing & storing revisions/pertinent revision data.

#Wiki Monitor
This bot is run by jvvg. Its' home page can be viewed [here](http://wiki.scratch.mit.edu/wiki/User:WikiMonitor).

#Vox Bot
This bot is run by KrIsMa. Its' home page  can be viewed [here](http://wiki.scratch.mit.edu/wiki/User:VoxBot).

#ThisIsAnAccount
This bot is run by Krett12. Its' home page  can be viewed [here](http://wiki.scratch.mit.edu/wiki/User:WikiMonitor).

View http://wiki.scratch.mit.edu/wiki/Scratch_Wiki:Bots/Areas for a general list of bot tasks.

Link Code dump:
Get the past 12 revisions to a page:
http://wiki.scratch.mit.edu/w/api.php?format=xml&action=query&prop=revisions&titles=Show_(block)&rvprop=user|comment|timestamp&rvstartid=1000000000&rvendid=1&rvlimit=12
How to get past 12 revisions with edits included?

PHP Code dump:
$revinfo_xml = new SimpleXMLElement(curl_get('http://wiki.scratch.mit.edu/w/api.php?format=xml&action=query&prop=revisions&titles=' . rawurlencode($page_info[$pageid]) . '&rvprop=user|comment|timestamp&rvstartid=' . $idtorestore . '&rvendid=' . $idtorestore));
  $comment = (string)$revinfo_xml->query->pages->page->revisions->rev->attributes()->comment;
  $revuser = (string)$revinfo_xml->query->pages->page->revisions->rev->attributes()->user;
  $timestamp = (string)$revinfo_xml->query->pages->page->revisions->rev->attributes()->timestamp;
  echo ' -> By ' . $revuser . ' at ' . $timestamp . ' (' . $comment . ')' . "\n";

$rev_xml = new SimpleXMLElement(curl_get('http://wiki.scratch.mit.edu/w/api.php?format=xml&action=query&prop=revisions&titles=' . rawurlencode($title) . '&rvprop=timestamp|user|comment|content&rvstartid=' . $oldrevid . '&rvendid=' . $oldrevid));
  $new_contents = (string)$rev_xml->query->pages->page->revisions->rev;