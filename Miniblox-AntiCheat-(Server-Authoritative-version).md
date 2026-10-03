> [!NOTE]
> Miniblox doesn't use this AntiCheat for *every* server.
> It actually only uses them for specific gamemodes (the ones that have PvP).
> The current list of what game modes (as of 1/1/26, it hasn't changed ever since this new AC's inception) that use this is:
> - KitPvP
> - Skywars
> - Eggwars
> - Bridge Duels
> - Classic PvP
> - OITQ
>
> Other servers (such as Murder Mystery, Parkour, player worlds / planets, etc.) are using the old ac.
>
> You can detect if the new AntiCheat is present by simply sending a few fake input packets (i.e. left, right, forward, backward, jumping, sneaking, and sprinting to false) and seeing if the server replies with a `SPacketPlayerReconciliation` packet.
> Miniblox calls servers with this AntiCheat, "combat servers".

> [!NOTE]
> Note that in i.e. creative or spectator mode (or just whenever you have fly permissions?), you are exempt from the AntiCheat.
> In the case you are exempt, the server will not reply with a reconciliation packet.
> Thus, it is recommended to check (and stop if the detection detects it) if you are making a detector.
> on gamemode change (for gamemodes like skywars and eggwars where you spawn in spectator mode, and then get set to a new gamemode and setback to a new position once the game starts)
> and on initial spawn


# Replication

When using the Server Authoritative version, the position packets don't actually do anything anymore.

Miniblox uses server authoritative movement:
Miniblox doesn't actually send your position, you give it the inputs / movements (left, right, forward, backward, jumping, sneaking, and sprinting) and your client position (for comparison?, at least for the desync lenience),
and it emulates your inputs to a position (relative to your old calculated position, of course).
At some point in time (usually ~20 ticks), if you are not moving (or moving less than a certain value?),
then it will snap to your client position that you provide (which can actually be used for a speed).
Miniblox then tells you the results of its 
If you gain too much server distance, you will be setback.
One of my old (because I got bored and realized that it desyncs a lot) speed bypasses
was spamming /resync a bunch of times in order to go faster (because the translation layer would set me back to resync, but then the anticheat would set me where I was, due to the last teleport position being away from).
Everything you can think of now uses the simulated position (except chunk loading), this includes fall damage, attacking, placing, and more.

# [PATCHED] Desync

> [!IMPORTANT]
> Desync has been patched today (6/12/2026). RIP Desync, 2025-2026. Instead of accepting your position every ~20 ticks, the anticheat now ignores your input if you don't increment your sequence number.

Desync is an exploit abusing lenience provided by the AntiCheat when you stop incrementing your input sequence number (i.e. if you go into an unloaded chunk).
You will desync from the server, and your position will only update every time the server resets your position (20 ticks).

# Bugs and Falses

This AntiCheat is very strict and very easy to false (and sometimes even bug).

Here's a list of falses that I know right now and remember:
- Throwing a fireball at someone will make them desync into the ground.
- Bridging too fast will sometimes (but less frequently as previously?) desync you into the void. (doesn't happen anymore? I think it's fixed)
- Sometimes you can be phased out of your own cage (same thing as the improper prediction / prediction into walls bug?)
- Sometimes the anticheat bugs out, flags you once, and then you can just collide against a wall (and the AntiCheat will improperly predict you into the wall)
