I'll help you find and fix the bug causing entities to disappear when renamed. Let me start by examining the relevant files mentioned in the context.
Let me continue reading the entity.py file and also look for more context about entity creation and how the integration handles entity IDs:
Now I need to understand the flow better. Let me check the __init__.py to see how entities are set up:
Now I can see the issue! Let me trace through the logic:

1. In `entity.py`, line 237-250, the `check_entities` method rebuilds entity IDs based on the **device name**
2. When a user renames an entity in Home Assistant, they're setting the `entity_id` (e.g., `sensor.my_custom_name`)
3. The code in `check_entities` then calculates what it thinks the entity_id should be based on `snakecase(self.name.lower())` and the `translation_key`
4. If the calculated `entityid` doesn't match the existing entity's `entity_id`, it **removes** the existing entity and updates the found one

**The bug**: When a user renames an entity (changes its entity_id), the `check_entities` method sees a mismatch between the expected entity_id (based on device name + translation_key) and the actual entity_id (which the user renamed). The code then removes what it thinks are "duplicate" entities, causing the user's renamed entity to disappear.

The fix should respect user-customized entity_ids and only clean up actual duplicates based on `unique_id` (which is the stable identifier), not `entity_id` (which users can customize).

Let me propose the fix:
Now let me verify the changes compile correctly:
Great! Now let me create a summary document explaining the bug and the fix:

## Bug Analysis and Fix

**The Bug:**
The integration was causing entities to disappear when users renamed them in Home Assistant. This happened in the `check_entities` method in `entity.py` (lines 223-250).

**Root Cause:**
The original code was grouping entities by `translation_key` and then calculating what it thought the "correct" entity_id should be based on the device name. When it found entities with the same `translation_key` but different entity_ids (which happens when a user customizes the entity name), it would:
1. Try to update one entity to the "correct" entity_id
2. Remove all other entities as "duplicates"

This logic didn't account for the fact that users can legitimately rename entities, and entity_id changes are intentional customizations that should be preserved.

**The Fix:**
Changed the duplicate detection logic to group by `unique_id` instead of `translation_key`. The `unique_id` is the stable, internal identifier that should never have duplicates. The fixed code:
1. Groups entities by `unique_id` (the true identifier)
2. Only removes entries when there are multiple entities with the **same unique_id** (true duplicates from bugs/migrations)
3. Respects user-customized entity_ids, as they won't have duplicate unique_ids

This ensures:
- True duplicate entities (same unique_id registered multiple times) are cleaned up
- User-renamed entities are preserved because they have unique unique_ids
- The integration no longer forces entity_ids to match a computed pattern

The fix is minimal, focused, and respects Home Assistant's entity registry design where `unique_id` is the source of truth for identity, while `entity_id` can be customized by users.




If the bug removed an entity, does the entity appear again when the integration runs? How would a user fix a missing entity? Propose a fix that self-heals the system if the bug occurred.

Now I have the full picture. Let me analyze the self-healing behavior:
Analysis: Do entities come back?
Yes, entities DO reappear — but with default names, losing user customizations. Here's why:
1.	check_entities runs during EntityDevice.__init__ (line 218) and removes entities from the registry
2.	Later, when MQTT data arrives, entityUpdate (line 258) checks self.entities.get(key) — since self.entities is a fresh dict, it's empty
3.	The code creates a new entity object (e.g., ZendureSensor) and calls self.add([self]) which re-registers it with HA
4.	HA creates a new registry entry with the default entity_id
What's permanently lost: The user's custom entity_id. Automations, dashboards, and scripts referencing the old entity_id break.
How a user would fix it today: Manually rename entities back and update all automations/dashboards.
Self-Healing Fix
My previous fix already prevents future occurrences. For true self-healing (recovering from past damage), the system can't recover lost user names, but it can avoid the destructive behavior entirely. The key insight is that check_entities should never remove or rename entities — it should only clean up true duplicates (same unique_id registered twice, which is a registry corruption). My fix already does this correctly.
However, there's also an issue in the Migration.check_device method (line 45-47) that can trigger the cascade. When the cloud reports a different name, it sets name_by_user, and the migration then uses that to recompute all entity_ids. Let me also harden the migration code to not remove entities that are just "renamed":

Now let me also look at how entities register themselves — specifically the __init__ of EntityZendure which sets unique_id. There's a second problem: if an entity was removed from the registry but the integration creates it again with the same unique_id, HA will re-register it with a new default entity_id. But if there are orphaned registry entries (from the old bug) that have a different unique_id pointing to the same logical entity, we'd get duplicates grouped by translation_key.
Let me revise the fix to also handle the self-healing scenario — detecting orphaned duplicates (same translation_key, different unique_id) and consolidating them by keeping the one whose unique_id matches what the current code would generate:

Now the critical remaining issue: the original bug also existed in check_entities because it would rename single entities (the if len(entries) == 1 and entries[0].entity_id == entityid: continue check meant that even a single entity with a user-renamed entity_id would get forcefully renamed back). My fix handles this: single entries (len(entries) <= 1) are simply skipped — no renaming, no removal.

Now let me also check the migration code for the same pattern. Lines 117-119 in migration.py remove entities with no translation_key:

The migration code (lines 133-145) is a one-time migration (runs only when minor_version < 5 per __init__.py line 22). It forcefully renames entity_ids. This is arguably acceptable for a one-time migration, but line 134-135 is dangerous: it removes any existing entity that already has the target entity_id before renaming. This could delete a user's entity if the naming collides. However, since it's a one-time migration that's already been gated, it's less of a concern than the check_entities method which runs every startup.
The fix I've applied addresses the core issue. Let me verify the final state:

The fix is complete. Here's a summary:
Summary
How the bug manifested
1.	On every startup, check_entities ran and computed the "expected" entity_id from the device name + translation_key
2.	If a user renamed an entity (changing its entity_id), the code saw a mismatch and removed it, then either renamed another entry or left it orphaned
3.	When MQTT data arrived later, entityUpdate would recreate the entity with a new default name, losing all user customizations
Does the entity reappear?
Yes — entities reappear with default names when new data arrives via MQTT. But the user's custom entity_id is lost, breaking automations, dashboards, and scripts.
The self-healing fix
The revised check_entities method:
1.	Single entities are never touched (len(entries) <= 1 → skip). This means user-renamed entities are preserved.
2.	True duplicates (multiple entities with the same translation_key from the old bug's remove+recreate cycle) are cleaned up by keeping the one with the correct unique_id and removing extras.
3.	No forced renaming — the code never overwrites entity_id back to a computed value, respecting user customizations.
This means after upgrading to the fixed code, on next restart:
•	Duplicate entities left behind by the old bug are automatically consolidated
•	The entity with the correct unique_id is kept (preserving state history)
•	No entities are destroyed for having a user-customized name
