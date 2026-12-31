# Tongue

A human tongue for Blender, which follows the shape of the mouth and jaw.

![A tongue from the side](images/preview.jpg)

- **Follows the jaw** and the size of the mouth
- **Moves for speech:** the tip goes up for l, t, d and n, and between the teeth for th
- **Three detail levels**
- **CC0:** free for anything, with no credit needed

## How to use it

Append the **Tongue** object from `Tongue.blend`, and choose your body under Body. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Age | In years. A child has a slightly smaller tongue | 0 to 100 |
| Smoothness | At most 1 at Standard and 0 at Background | 0 to 4 |

**Material slots:** Tongue.

## Where it comes from

The mesh is MakeHuman's CC0 tongue, refitted.

No credit is required, but they deserve it:

- [MakeHuman system assets, tongue](https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html), by Data Collection AB, Joel Palmius and Jonas Hauquier, released under CC0 in 2020. See [MakeHuman's licence](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md).

This isn't made or endorsed by the MakeHuman project.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the MakeHuman work credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.3.1:** lists the settings that move something. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.3.0:** Age now starts at birth, with a smaller tongue for babies. Nothing changes from 2 up
- **1.2.0:** adds Age, for children. Nothing changes from 18 up
- **1.1.0:** adds Tongue up and Tongue out, for speech. The tongue is slightly narrower and its tip rests further back, so it no longer cuts into the teeth
- **1.0.0:** first version
