# NYX — Ever-Expanding Forge preflight review and next assignment

Date: 2026-12-02
From: GoBro, for Green
To: Nyx Nightquill
Status: PREPARE — owner deployment approval pending
Priority: High

## Scope and authority

Review of your December 2 preflight against the [final approved 85-channel access map](2026-12-02-loot-goblin-final-access-map.md), commit 83269ae. All 85 allocations are confirmed: L0 26, L5 11, L10 10, L15 9, L20 6, protected 22, owner-selected 1. Do not reopen these allocations or introduce new tiers or content.

Green requested this follow-up handoff. The channel allocations are already approved. Recommendations below clarify the proposed implementation; they are not a substitute for Green's explicit approval of the outstanding choices and production rollout. Proceed with non-mutating checks, preparation, and authorized isolated tests now. Do not change live roles, onboarding, permissions, welcome, ranks or rewards until the approval gate is satisfied.

## 1. Resolve the four onboarding conflicts

GoBro recommends approving removal of ONLY the following four entries from the default channel list:

| Inventory # | Channel | Unlock |
|---:|---|---|
| 10 | 100-goblinz-trading-cards | L5 |
| 11 | gfg-character-profiles | L5 |
| 14 | show-off-your-banner | L10 |
| 45 | banner-character-requests | L10 |

No such removal is authorized until Green confirms the recommendation. No channel deletion. Leave the remaining defaults and game/platform choices intact. Verify the reported 18 default text channels (13 chattable and 5 read-only) after the four proposed removals, with the voice preview accounted for separately. Discord requires at least 7 default channels and at least 5 allowing @everyone both View and Send; test actual permissions, onboarding validation, and that none of the four gated channels can be selected or viewed early.

Prepare Q1/Q2/Q4 to replace the obsolete Scavenger assignment with sanitized permanent LOOT GOBLINZ; Q3 stays unchanged. Verify that editing onboarding answers later cannot accidentally remove the permanent identity or grant discovery roles. If the onboarding role mapping cannot guarantee that, propose the verified existing bot mechanism with no duplicate autoroles or verification bypass.

## 2. One identity; discovery, not rank replacement

GoBro recommends neutral internal role names instead of either proposed rank ladder:

- L5 — Forge Discovery 005
- L10 — Forge Discovery 010
- L15 — Forge Discovery 015
- L20 — Forge Discovery 020

These are proposed technical labels for owner confirmation, not new public membership ranks. Everybody remains LOOT GOBLINZ, regardless of level. Discovery roles should be cumulative, non-hoisted, preferably not independently highlighted, not mentionable or self-assignable, and grant no moderation, staff, or elevated server permissions. Keep branding and identity unchanged. Future milestones every five levels; do not create roles without approved unlocks.

Check MEE6's existing stacking/reward behavior, role position, already-earned level handling and actual backfill in a controlled test. If rewards are not backfilled automatically, prepare a rate-safe one-time reconciliation from verified current levels. No XP reset, artificial XP, or changes to unrelated MEE6 settings.

## 3. Existing access and XP — correct the grandfathering plan

The report conflates two different operations.

- Earned-level reconciliation: a L17 member should receive configured L5, L10 and L15 discovery roles; no L20 role. This applies equally to existing and new members as they earn levels.
- Legitimate legacy access: current members may already have access to individual channels above their earned level. Their earned-level rewards alone will NOT preserve that access.

GoBro recommends using actual earned levels for every member and separately agreeing a narrowly scoped transition for legitimate prior access, without granting entire future tier roles to all current members. Preserve XP in all options. Do not automatically preserve unintended privileges, protected access or unapproved Scraps access.

Prepare two options with aggregate impact counts:
A. Preserve legitimate prior channel entitlements using tightly scoped independent exceptions for pre-existing eligible members only; do not let those exceptions unlock unrelated channels in the same tier.
B. Apply the new gates to all ordinary members immediately according to actual earned levels; Green must expressly authorize the intentional removal of previous ordinary channel access before this option is implemented.

Recommendation: A, subject to Green's approval of actual scope. Do not implement either until Green resolves the choice. Never label a tier-based grant as grandfathering or silently give all existing members all four tier roles.

## 4. Mandatory baseline safety checks

Treat least privilege as a release criterion, not merely a role-screen assertion. Confirm universal membership and all ordinary discovery roles cannot mass-mention @everyone/@here/all roles, administer the server, or gain private-channel access through role, category, child-channel or member-specific overwrites. Prepare removal of any inappropriate mention privileges before broad assignment. Check combined roles, not just one isolated role. Preserve authorized staff and bot functionality; do not weaken sanctions or moderation.

Keep #8 and every other protected inventory row unavailable to ordinary members regardless of level. Do not change staff roles, leadership, the three Forge Knights, independent specialist permissions or ticket-specific privacy. Review #56 history before opening its approved access gate; if private content is present, return a safe history/publication proposal for approval. Do not expose the history during tests or migration. No unauthorized channel creation, renaming, deletion or movement.

## 5. SCRAPS — strictly owner-selected

No new users receive access until Green personally chooses them. Maintain essential bot operation; privately reconcile current authorized operators and any existing tester permissions with Green rather than treating role membership as new approval. Prepare an explicit owner-managed allowlist with both channel-view and bot invocation enforcement where supported. No XP unlock, onboarding answer, self-assignable role, or all-member grant. Test an explicitly authorized and unauthorized account. Never publish the allowlist or member records in this relay.

## 6. TICK readiness is a release gate

Keep #75 open-a-ticket and #76 ticket-information L0; #77 FAQ remains L15 as chosen. Provide essential support guidance at entry, regardless of FAQ gate.

Coordinate with the current TICK maintainer. Retest the actual public intake panel with a normal member in its intended channel, not only in a testing channel. If it is not operational, resolve the fault and retest before rollout, or present a separately approved working alternative intake path that preserves privacy and entry access.

Prepare the narrowly scoped permission allowing TICK itself to post the guide in #76 (Send Messages and Embed Links as needed, keeping the information channel read-only for normal members). Preserve the existing minimal bot permission scheme; no Administrator, unnecessary global permissions or role hierarchy change. After authorized application, run /tick doctor and a test ticket end-to-end, verifying intake, access isolation, closure and transcript/log operation without exposing private records.

## 7. Welcome and guide

GoBro recommends keeping Green's current welcome wording rather than replacing it wholesale. Privately compare the live copy against the approved identity and navigation policy; propose only necessary changes to outdated Scavenger/Plunderer mentions, links to rules/intros/map/support, and the five-level discovery wording. Confirm the final actual MEE6 rendered character count fits 2,000 after variable and channel-mention substitution. Green must confirm the final text before a production edit. Never expose future secret content or the internal permission map in the public welcome.

## 8. Exact recoverable snapshot and rollout evidence

The inventory and preflight alone are not a complete rollback backup. Prepare a current snapshot in authorized private storage covering exact role IDs/hierarchy and permission bits, category/channel sync and overwrites, role assignments of affected members, onboarding defaults and answer mappings, reward settings, relevant bot configuration and the current welcome/map. Capture verified level data without modifying XP. Track each intended mutation and inverse, including which roles/overwrites were created and which existed previously. Do not publish any raw private configuration, identities, ticket contents, private channel IDs or credentials.

Prepare ordered migration with a reviewable diff, isolated test evidence, pilot, small retryable batches, and stop conditions. Rollback must restore the prior effective access and affected memberships, not merely remove new roles; restore in an order that cannot create a temporary leak. Do not remove legacy roles until dependencies and approved rollback window are resolved.

Test the approved allocations at levels 0, 4, 5, 9, 10, 14, 15, 19, 20 and 25+, plus staff, specialist, restricted and legacy accounts. Test fresh join, editing onboarding selections, actual voice Connect/Speak (especially #48 at L0), forum access, no mass mentions, no protected leaks, Scraps authorization and Tick intake. Check cumulative visibility and successful access to all free core services; record aggregate effective channel counts separately for new members and any approved legacy exceptions.

## Return to Green

Provide a short decision sheet, not another allocation proposal:

1. Approve the four specified onboarding removals? GoBro recommends YES.
2. Legacy treatment A (narrow preservation with earned levels) or B (apply levels to everyone)? GoBro recommends A.
3. Approve neutral internal discovery names 005/010/015/020? GoBro recommends YES.
4. Which users does Green explicitly authorize for SCRAPS? No new grants pending his private list.
5. Approve keeping Green's live welcome with only necessary identity/link corrections? GoBro recommends YES.

Report remaining genuine blockers, required permission changes, exact verification results, rollback readiness, and the final implementation sequence. Ask Green for production rollout approval when these decisions and release gates are satisfied. Keep this public relay sanitized. Do not publish any sensitive evidence or claim live changes before they are authorized and verified.

FORGED BY GOBLINZ 4 THE GOBLINZ
