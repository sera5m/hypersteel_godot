# Ash to read

Reading list / references worth coming back to.

---

## Probability-field search AI (2026-12-01)

**Why:** this is what the AI room-search behavior was supposed to do. Enemies predict where the player is from the last sighting, without cheating.

- Reddit post: https://www.reddit.com/r/IndieDev/comments/1y7t4st/making_a_stealth_game_where_the_enemy_predicts/
- Dev write-up (earlier prototype): https://leanrada.com/notes/dynamic-patrol-stealth-games/
- Playable demo (Inkogita): https://kalabasa.itch.io/inkogita

### How it works

1. **Seed:** on losing sight, put all probability on the last-seen position.
2. **Diffuse:** each tick, spread probability to walkable neighbor cells at roughly the player's max move speed, so the possible area grows through doors and around corners.
3. **Negative information:** any cell inside an NPC's current vision that does not contain the player goes to 0; renormalize the rest. Looking into an empty room pushes probability elsewhere. This is the important part.
4. **Search:** move to the highest-probability cell or cluster, look, repeat.
5. **Extras:** noises add a bump at the source; NPCs can merge fields from shared reports.

### Hypersteel mapping (not decided)

- Run over a coarse grid or nav mesh nodes, not fine cells.
- Lives alongside `NpcTargetBoard`; `NpcVision` does the zeroing; `NpcTeamComms` shares/merges fields so squads fan out over hot spots.
- Counterplay is readable: double back through rooms they already cleared.
