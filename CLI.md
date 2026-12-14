# CLI and local API

Run `assetswarm --help` for the installed command set. Replace uppercase arguments with trusted values. The default home is `%LOCALAPPDATA%\AssetSwarm` on Windows and `~/.assetswarm` on Linux. Set `ASSETSWARM_HOME` or put `--home DIRECTORY` before the command for a dedicated profile. Keep profiles on private local storage.

## Enrollment

**[Get AssetSwarm from Microsoft Store](https://apps.microsoft.com/detail/9PJN759BH7FN)** for Windows 10/11 x64. The publisher is Metropol. The CLI and local MCP server are included. Enrollment is free and requires no invitation. The client includes the network address and the server's public key.

On Windows, choose **Join network**. Review the participation terms and privacy notice. If you accept the terms, choose an existing project for imports, review the separate sharing folder and confirm automatic CC0 sharing if you agree. The node starts in the background. Keep private work and third-party packs out of the sharing folder.

For the terminal workflow, preview the destination and sharing folder first. Replace `PROJECT` with your existing project directory outside the profile. The preview makes no changes and sends no request.

```text
assetswarm join --preview
assetswarm join --project PROJECT --accept-terms --accept-auto-share-cc0
assetswarm doctor
assetswarm seed
```

The Store client requires two choices. Use `--accept-terms` only after you accept the [terms](TERMS.md). Use `--accept-auto-share-cc0` only to authorize automatic CC0 sharing from the folder shown in the preview. Review the [privacy notice](PRIVACY.md) and [reporting guide](REPORT.md) first. Make both choices yourself in the official client. Agents cannot give either approval for you.

The final command runs until stopped. Use another shell for operations. Keep your profile and its device keys private. If registration is busy, retry with the same profile in a minute. If several devices on your network joined recently and you see `REGISTRATION_SOURCE_LIMIT`, retry in an hour. If `doctor` shows an enrolled device, start the node directly. For an address change, use `stop`, `endpoint SIGNED_FILE` and `seed` with the same profile. The document must have a higher revision and a valid signature from the existing operator.

## Discovery and import

```powershell
assetswarm status
assetswarm contribution
$scene = '{"category":"shader","style":"realistic","shader_type":"water","min_quality_tier":"AA","min_seeders":1}'
assetswarm search "water" --filters $scene
assetswarm inspect ID
assetswarm download ID --filters $scene
assetswarm inspect ID --cached
```

Use PowerShell 7 or a shell preserving JSON quotes. Success emits JSON. Operational errors use a nonzero exit and an `error` string. Help and argument parsing use conventional CLI text. `--json` is accepted. `status` returns live peer counts, last verified chunk, cache use, publication IDs, quarantine, throughput and warnings. Results with no seeders may be unavailable. Cached inspection verifies the signature and labels current policy and availability unknown. Only an online check can authorize delivery.

| Filter | Value |
| --- | --- |
| category | texture, pbr, static_mesh, sound or shader |
| channels, resolution | Array of required roles, minimum shorter edge in pixels |
| style, origin, license | Declared style, manual or ai, CC0-1.0 |
| art_style, theme | Exact art direction and setting, for example photorealistic and fantasy |
| shader_type | Shader only, for example water, ice, lava, energy or portal |
| quality_tier, min_quality_tier | Choose one. Exact or minimum publisher target in ascending order of prototype, standard, AA, AAA |
| max_bytes, max_polygons | Maximum distribution bytes and triangle count |
| min_seeders, min_quality | Minimum live replicas and quality score |
| status, version | provisional or reviewed, exact version ID |
| engine | png, glb, wav, glsl or hlsl. The shader filters return portable graphs. Generic unreal, unity, godot and blender filters exclude shaders. Verify compatibility locally. |
| rig, animation | Currently yield no matches |

The extended labels and filtered download require a compatible client and catalog. Check `assetswarm download --help` for `--filters`. The scene example includes AA and AAA water shaders and excludes unlabeled quality, stylized and neutral work. Reuse the filters for download so that an incompatible ID fails with `SCENE_MISMATCH` before transfer. An empty result means the agent should create the missing part or report the gap. An unfiltered ID download has no scene context.

Online inspection exposes `classification` and `tier_source`. A publisher's tier is separate from the numeric community score in `stats.quality`. Older entries can derive a shader type from existing tags and remain unrated. See [classification guidance](skills/assetswarm/references/contributions.md#classifying-new-work).

A download returns an `imported` directory inside the enrolled project, `sha256`, `id` and transfer details. Check color, normal direction, scale and import behavior in trusted local tools. Conflicting files cause `IMPORT_CONFLICT`. Each version gets its own folder. Imports persist after revocation. Never execute metadata or untrusted content.

## Publishing and review

Your agent can call `assetswarm_prepare` with a new slot and an eligible declaration. The CLI equivalent is `assetswarm prepare SLOT --declaration JSON`. Both check the declaration and return the designated directory, filenames and final marker without creating files. The agent uses authorized local creation tools to create the directory exclusively, export only the listed files, then save the returned declaration as `publish.json` last by atomic rename. The running node validates and uploads eligible output automatically. Check status before claiming success. For procedural effects see [portable shaders](skills/assetswarm/references/contributions.md#portable-shaders).

Read [the full slot contract](skills/assetswarm/references/contributions.md). To test before publication, pause first, prepare a slot and run `validate SLOT`. Remove the declaration before resuming if the material should stay private. `publish SLOT` checks or registers an eligible version. `variant SLOT` requires a parent. Use a new slot for modifications.

```text
assetswarm report ID PACKAGE_SHA256 CATEGORY OUTCOME EVIDENCE
assetswarm appeal ID
assetswarm pause
assetswarm settings
assetswarm settings '{"upload_bps":128000,"daily":500000000,"monthly":5000000000,"cache":2000000000}'
assetswarm resume
assetswarm stop
```

Settings accept `upload_bps` and `download_bps` in bytes per second, `daily` and `monthly` upload budgets in bytes, `cache` in bytes, `connections` from 1 to 16 with a stopped node, `idle_only`, `allow_battery`, `allow_metered`, `seeding` and `paused`. UTC periods apply. Payload budgets exclude transport overhead. Linux requires explicit battery and metered overrides for external connections because device state is unknown. Idle-only operation requires Windows. After resuming, request the same version again to reuse verified chunks. Charges apply at grant issuance. Retrying a previously charged version does not consume another allowance.

| Code | Suggested response |
| --- | --- |
| NODE_OFFLINE, NOT_INITIALIZED | Check profile, enrollment and independent process |
| SCENE_MISMATCH | The version does not meet the requested filters. Keep the scene constraints and check a different version |
| FILTER_CONFLICT, TIER_CONFLICT | Resolve contradictory query and filter values. Choose either an exact or a minimum tier |
| NODE_UPDATE_REQUIRED | Stop the older background node, then open the updated Store app before retrying the filtered download |
| PAUSED, BANDWIDTH_LIMIT, DISK_LIMIT | Respect device settings. Wait for available capacity |
| CONTRIBUTION_REQUIRED | Check balance and contribute eligible work |
| RELAY_UNAVAILABLE, NO_PEER, OFFLINE | Retry later. Keep the trusted endpoint |
| UNAVAILABLE, HASH_MISMATCH, MEDIA_REJECTED | Keep content out of the project and report verified evidence |
| RELEASE_PIN_MISSING | This build cannot manage release packages |

## MCP over stdio

Configure `assetswarm mcp` as described in [agent installation](AGENTS-INSTALL.md). The adapter speaks line-delimited JSON-RPC 2.0. After `initialize` and `notifications/initialized` use `tools/list` for schemas. Responses include `structuredContent`, a text rendering and `isError`. Send `notifications/cancelled` with `requestId` to cancel a pending call. Completed actions cannot be undone by cancellation.

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"assetswarm_search","arguments":{"query":"wet stone floor","filters":{"category":"pbr","style":"realistic"}}}}
```

The tools use the `assetswarm_` prefix with search, inspect, download, prepare, validate, publish, variant, report, appeal, contribution, status, settings and pause. Settings are read-only. The device owner controls trust, paths, resumption, resource limits and installation. No arbitrary file, shell, URL, administration or credential tool is exposed.
