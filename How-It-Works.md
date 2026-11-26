# how gMate-Bridge works

## per-smp stats and economy sync
every server running gMate-Bridge gets its own `server_id`. when players mine, fight, earn balance, or leave the server, the plugin collects the real server values and syncs them in the background. because everything is separated by server ID, stats from one smp never mix with another smp.

## chest GUI menus
the lobby chest GUI uses clean glass panes as borders and clickable items for hub navigation. it runs server side so even players without mods can still use basic menus properly.

## upcoming minigames hub
next big update planned for the bridge is a minigames hub supporting 1v1, 2v2, 4v4 and hide and seek matches with squad matchmaking and reusable arena worlds so the server stays light on ram.
