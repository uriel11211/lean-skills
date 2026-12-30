---
name: roblox-skills-pro
description: "23 professional Roblox development guides in one skill: Luau, architecture, networking, security, data stores, game systems, characters and animation, NPC AI, physics, input, UI, audio, worlds, monetization, analytics, performance, testing and Studio MCP. Use for writing, fixing or reviewing any Roblox game code."
license: MIT
---

# Roblox skills pro

Open only the guide that the task needs. Skill names mentioned inside a guide mean the guide of that name here. For review tasks start with `roblox-code-review`; for anything a client can trigger also open `roblox-security`.

| Guide | Covers |
|---|---|
| `guides/roblox-analytics-liveops/GUIDE.md` | Analytics and live ops - AnalyticsService economy/funnel/onboarding/progression/custom events, player segments, experience configs via ConfigService, A/B experiments, badges, experience notifications, timed events, daily rewards, |
| `guides/roblox-architecture/GUIDE.md` | Roblox project structure and client/server model - replication, where code and assets belong (ServerScriptService, ReplicatedStorage, StarterPlayer), RunContext, service/controller bootstrapping, player/character lifecycle, Collec |
| `guides/roblox-audio/GUIDE.md` | Sound and music - the Audio API (AudioPlayer, AudioEmitter, AudioListener, AudioDeviceOutput, Wire, effects, faders), classic Sound/SoundGroup, 2D vs 3D audio, music and SFX volume, client vs server playback, asset permissions, st |
| `guides/roblox-characters-animation/GUIDE.md` | Characters and animation - Humanoid properties/states, spawning (LoadCharacterAsync), health and damage, HumanoidDescription appearance, Animator/AnimationTrack playback, priorities and markers, default animation replacement, Tool |
| `guides/roblox-code-review/GUIDE.md` | Review Roblox/Luau code for exploits, data loss, memory leaks, performance problems, lifecycle bugs, policy issues, and deprecated or superseded APIs, using a severity-ranked checklist and the full 2026 deprecation map. |
| `guides/roblox-data-stores/GUIDE.md` | Persistence and cross-server data - DataStoreService (UpdateAsync, retries, budgets, limits), session locking with ProfileStore, schema migrations, OrderedDataStore leaderboards, MemoryStore queues/sorted maps/hash maps, Messaging |
| `guides/roblox-game-systems/GUIDE.md` | Recipes for common systems built on server authority - currency service and leaderstats, XP/levels, round loops with intermission and teams, validated melee/ranged combat, inventory and tools, soft-currency shops, obby checkpoints |
| `guides/roblox-input/GUIDE.md` | Player input and cameras across keyboard/mouse, touch, gamepad, VR - Input Action System (InputContext, InputAction, InputBinding), UserInputService (PreferredInput, gameProcessedEvent, mouse lock), ContextActionService, reserved |
| `guides/roblox-luau/GUIDE.md` | Modern, type-safe Luau for Roblox, covering --!strict and the new type solver, generics, string interpolation, if-expressions, task library, require-by-string, module/OOP patterns, error handling with retries, buffer/vector, and l |
| `guides/roblox-monetization/GUIDE.md` | Robux monetization - developer products with idempotent ProcessReceipt, passes, pass free trials, subscriptions, rewarded video ads, personalized shops, regional pricing and trade arbitrage, paid random item policy (PolicyService) |
| `guides/roblox-networking/GUIDE.md` | Client-server communication - RemoteEvent, UnreliableRemoteEvent, RemoteFunction, what survives serialization, typed remote modules, server validation and rate limiting, bandwidth (deltas, buffers, batching), synced time, Zap/Blin |
| `guides/roblox-npc-ai/GUIDE.md` | NPCs and enemy AI - PathfindingService (CreatePath, ComputeAsync, costs, modifiers, links, blocked paths), chase/follow loops, state machines, perception and line of sight, spawning/pooling, scaling to many NPCs. |
| `guides/roblox-open-cloud/GUIDE.md` | Open Cloud REST APIs and HttpService - API keys/OAuth, v2 patterns, data/memory stores from outside, publishMessage, place publishing, server restarts, Luau execution, bans, configs/experiments, notifications, webhooks with roblox |
| `guides/roblox-performance/GUIDE.md` | Performance diagnosis and optimization - MicroProfiler, Script Profiler, Developer Console, Scene Analysis, Luau heap and memory categories, memory leaks, network/replication cost, rendering and physics cost, streaming, native cod |
| `guides/roblox-physics/GUIDE.md` | Physics and spatial queries - Raycast/Blockcast/Spherecast, overlap queries, collision groups, Touched pitfalls, collision summaries (impact point/normal/speed), assemblies and welds, mover constraints replacing BodyMovers, mechan |
| `guides/roblox-security/GUIDE.md` | Anti-exploit design - never trust the client, validate every remote argument (NaN, spoofed instances, strings), rate limiting, ProximityPrompt/ClickDetector abuse, network ownership, movement and hit validation, economy/trade dupl |
| `guides/roblox-studio-mcp/GUIDE.md` | Drive Roblox Studio from an AI agent via the built-in Studio MCP server - connecting Claude Code, Codex, Cursor, OpenCode, Gemini CLI; tools to explore the DataModel, read/edit scripts, run Luau in edit/server/client, playtest, re |
| `guides/roblox-teleport-matchmaking/GUIDE.md` | Multi-place and multi-server games - universes and places, TeleportAsync with TeleportOptions (ReservedServerId, VipServerId, specific servers, teleport data), retrying failed teleports, secure access control, lobby-to-match flows |
| `guides/roblox-testing/GUIDE.md` | Testing Roblox code - testable modules with dependency injection, Jest Lua (runCLI, .spec files), legacy TestEZ, running tests in Studio, via Studio MCP, run-in-roblox, or CI with Open Cloud Luau Execution, Lune for pure Luau, mul |
| `guides/roblox-text-chat/GUIDE.md` | Chat and text safety - TextChatService (channels, SendAsync, ShouldDeliverCallback, OnIncomingMessage, commands, bubbles, custom UI, platform-integrated chat and TextChannelWindow migration due May 2027), mandatory TextService fil |
| `guides/roblox-tooling/GUIDE.md` | Professional Roblox toolchain - Studio Script Sync vs Rojo, Rokit, Wally/pesde packages, luau-lsp with sourcemaps, StyLua, selene, darklua, Lune, roblox-ts, .luaurc, git, GitHub Actions CI and Open Cloud publishing. |
| `guides/roblox-ui/GUIDE.md` | Responsive cross-platform UI - ScreenGui and safe areas (ScreenInsets), Scale vs Offset, UIListLayout flex/UIFlexItem, constraints, StyleSheets/tokens/themes, RichText, gamepad/touch navigation, UIDragDetector, CanvasGroup, tweens |
| `guides/roblox-world-building/GUIDE.md` | Building worlds with code - parts, models and pivots, materials, Lighting (LightingStyle, Atmosphere, post-processing), day/night, Terrain API, in-game CSG and destruction (GeometryService Subtract/Union/Fragment), ProceduralModel |

Source: https://github.com/EL4CTEO/roblox-skills, commit 1cf65e4 (MIT, licence in `guides/`). Content unchanged; 23 skills were combined under one index. Not affiliated with Roblox Corporation.
