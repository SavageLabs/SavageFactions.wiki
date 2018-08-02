# Savage Factions Permissions List
## Factions Kits Help
  Admin Kit - All Factions Permissions To Handle Anything Inside of Savage Factions.
  Mod Kit - All Factions Permissions Exempting Configuration Modification/Persistance.
  HalfMod Kit - Claiming, Bypassing, Kicking and Factions ChatSpy for ANY Faction.
  FullPlayer Kit - Mostly Any Permission That is Needed for a Regular Factions Player without some enhanced feature permissions.
  HalfPlayer Kit - Mostly Any Permission That is Needed for a Regular Factions Player without Faction Creation Permissions, and Title Permissions
  




  factions.kit.admin:
    description: All faction permissions.
      factions.kit.mod
      factions.config
      factions.lock
      factions.reload
      factions.save
      factions.modifypower
      factions.ahome
      factions.setmaxvaults

  factions.*:
    description: This is just an alias for factions.kit.admin
      factions.kit.admin

  factions.kit.mod:
    description: All faction permissions but configuration and persistance.
      factions.kit.halfmod
      factions.disband.any
      factions.setpeaceful
      factions.setpermanent
      factions.setpermanentpower
      factions.powerboost
      factions.sethome.any
      factions.money.*
      factions.join.any
      factions.join.others
      factions.admin.any
      factions.mod.any

  factions.kit.halfmod:
    description: Zones, bypassing, kicking, and chatspy
      factions.kit.fullplayer
      factions.managesafezone
      factions.managewarzone
      factions.bypass
      factions.kick.any
      factions.ownershipbypass
      factions.chatspy
      factions.show.bypassexempt

  factions.kit.fullplayer:
    description: Can also create new factions and use title colors.
      factions.kit.halfplayer
      factions.create
      factions.title.color

  factions.kit.halfplayer:
    description: Can do all but create factions.
      factions.admin
      factions.autoclaim
      factions.promote
      factions.chat
      factions.claim
      factions.claim.line
      factions.claim.radius
      factions.deinvite
      factions.description
      factions.disband
      factions.help
      factions.home
      factions.invite
      factions.join
      factions.kick
      factions.leave
      factions.list
      factions.map
      factions.mod
      factions.money.kit.standard
      factions.noboom
      factions.open
      factions.owner
      factions.ownerlist
      factions.power
      factions.power.any
      factions.relation
      factions.sethome
      factions.show
      factions.stuck
      factions.tag
      factions.title
      factions.version
      factions.unclaim
      factions.unclaimall
      factions.scoreboard
      factions.showinvites
      factions.seechunk
      factions.monitorlogins
      factions.top
      factions.togglealliancechat
      factions.vault
      factions.mapheight
      factions.ban
      factions.fly
      factions.tnt
      factions.checkpoint
      factions.rules
      factions.setwarp
      factions.banner
      factions.vault
      factions.getvault

  factions.admin
    description: hand over your admin rights
  factions.admin.any
    description: give or revoke admin status for any player in any faction
  factions.announce
    description: announce things to the peasants
  factions.autoclaim
    description: auto-claim land as you walk around
  factions.bypass
    description: enable admin bypass mode
  factions.chat
    description: change chat mode
  factions.chatspy
    description: enable admin chat spy mode
  factions.claim
    description: claim land where you are standing
  factions.claim.radius
    description: claim land in a large radius
  factions.config
    description: change a conf.json setting
  factions.create
    description: create a new faction
  factions.deinvite
    description: remove a pending invitation
  factions.description
    description: change the faction description
  factions.disband
    description: disband a faction
  factions.disband.any
    description: disband another faction
  factions.help
    description: display a help page
  factions.home
    description: teleport to the faction home
  factions.invite
    description: invite a player to your faction
  factions.join
    description: join a faction
  factions.join.any
    description: join any faction, bypassing invitation process for closed factions
  factions.join.others
    description: specify another player in the join command, to move them to the specified faction
  factions.kick
    description: kick a player from the faction
  factions.kick.any
    description: kick anyone from any faction
  factions.leave
    description: leave your faction
  factions.list
    description: see a list of the factions
  factions.lock
    description: lock all write stuff
  factions.managesafezone
    description: claim land as a safe zone and build/destroy within safe zones
  factions.managewarzone
    description: claim land as a war zone and build/destroy within war zones
  factions.map
    description: show the territory map, and set optional auto update
  factions.mod
    description: give or revoke moderator rights
  factions.mod.any
    description: give or revoke moderator rights for any player in any faction
  factions.money.balance
    description: show your factions current money balance
  factions.money.balance.any
    description: show money balance for factions other than your own
  factions.money.deposit
    description: deposit money into a faction bank
  factions.money.withdraw
    description: withdraw money from your faction bank
  factions.money.withdraw.any
    description: withdraw money from your factions other than your own
  factions.money.f2f:
    description: transfer money from faction to faction
  factions.money.f2p:
    description: transfer money from faction to player
  factions.money.p2f:
    description: transfer money from player to faction

  factions.money.kit.standard:
      factions.money.balance
      factions.money.balance.any
      factions.money.deposit
      factions.money.withdraw
      factions.money.f2f
      factions.money.f2p
      factions.money.p2f

  factions.money.*:
      factions.money.kit.standard
      factions.money.balance.any
      factions.money.deposit
      factions.money.withdraw
      factions.money.withdraw.any
      factions.money.f2f
      factions.money.f2p
      factions.money.p2f

  factions.noboom:
    description: toggle explosions (peaceful factions only)
  factions.open:
    description: switch if invitation is required to join
  factions.owner:
    description: set ownership of claimed land
  factions.ownerlist:
    description: list owner(s) of this claimed land
  factions.ownershipbypass:
    description: bypass ownership restrictions within own faction's territory
  factions.setpeaceful:
    description: designate a faction as peaceful
  factions.setpermanent:
    description: designate a faction as permanent
  factions.setpermanentpower:
    description: set permanent power for a faction
  factions.stuck:
    description: teleports player outside a faction
  factions.power:
    description: show player power info
  factions.power.any:
    description: view an other players power level
  factions.powerboost:
    description: apply permanent power bonus/penalty to specified player or faction
  factions.relation:
    description: set relation wish to another faction
  factions.reload:
    description: reload data file(s) from disk
  factions.save:
    description: save all data to disk
  factions.sethome:
    description: set the faction home
  factions.sethome.any:
    description: set faction home for another faction
  factions.show:
    description: show faction information
  factions.show.bypassexempt:
    description: show exempt faction information
  factions.tag:
    description: change the faction tag
  factions.title:
    description: set or remove a players title
  factions.title.color:
    description: set yours or other player's titles to be colored.
  factions.version:
    description: see the version of the plugin
  factions.unclaim:
    description: unclaim the land where you are standing
  factions.unclaimall:
    description: unclaim all of your factions land
  factions.scoreboard:
    description: ability to toggle scoreboards
  factions.showinvites:
    description: show pending invites to your faction
  factions.seechunk:
    description: see the chunk you stand in
  factions.setwarp:
    description: set a warp for your faction
  factions.warp:
    description: access your faction warps
  factions.modifypower:
    description: modify other player's power
  factions.monitorlogins:
    description: monitor join and leaves of faction members
  factions.claim.line:
    description: claim in a line
  factions.top:
    description: sort factions
  factions.togglealliancechat:
    description: toggle alliance chat on and off
  factions.dontlosepoweroffline:
    description: Don't lose power for being offline.
  factions.ahome:
    description: Ability to send players to their faction home.
  factions.autoleavebypass:
    description: Bypass autoleave.
  factions.vault:
    description: Access faction vault.
  factions.setmaxvault:
    description: Set a faction's max vaults.
  factions.mapheight:
    description: Set your /f map height.
  factions.ban:
    description: Ban players from Factions
  factions.fly:
    description: Allow use of /f fly
  factions.rules:
    description: add/remove/set rules for your own faction.
  factions.checkpoint:
    description: set or go to faction checkpoint
  factions.tnt:
    description: add/take from faction bank
  factions.near:
    description: get nearby faction members
  factions.upgrades:
    description: open upgrade menu
  factions.freecam:
    description: enable/disable freecam
  factions.getvault:
    description: get faction vault item
  factions.coleader:
    description: promote member to co leader
  factions.tpbanner:
    description: teleport to banner
  factions.banner:
    description: create banner
  factions.killholos:
    description: kill invisible holograms
  factions.stealth:
    description: Enter faction stealth mode
  factions.coords:
    description: broadcast your coords to the player
