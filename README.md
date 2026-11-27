# Mechanism and Animated Texture Specialist for Claude Code

Use for working 3D props, controls, readouts, or indicators baked into a static texture. Builds editable behavior and tests it against the depicted action.

## Install

1. Review the [agent definition](.claude/agents/mechanism-texture-specialist.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-mechanism-texture-specialist/main/.claude/agents/mechanism-texture-specialist.md).
2. Save it as `.claude/agents/mechanism-texture-specialist.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/mechanism-texture-specialist.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `mechanism-texture-specialist`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use mechanism-texture-specialist on this assignment. Turn the baked scale dial into a working indicator. Keep the housing fixed, expose a load control, and show the needle at rest, half load and full load.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

Return the control name and units, mapping, source asset, dependent textures, test inputs and frame evidence. Coordinate interaction timing with the animator and give physical cue times to the sound team.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
