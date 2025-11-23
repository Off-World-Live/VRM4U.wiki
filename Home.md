# Off World Live VRM4U Fork

This is **Off World Live's fork** of [VRM4U](https://github.com/ruyo/VRM4U) - an Unreal Engine plugin for importing VRM files and working with VRM avatars.

**Original Plugin:** [ruyo/VRM4U](https://github.com/ruyo/VRM4U)  
**Original Author:** [@ruyo_h](https://twitter.com/ruyo_h)  
**Our Fork:** [Off-World-Live/VRM4U](https://github.com/Off-World-Live/VRM4U)

## What We Added

Off World Live extended VRM4U to work with **non-VRM skeletons** for markerless motion capture using XR Animator and the VMC protocol.

### New Features:
- **Performance Profile System** - Switchable update modes (Performance/Balanced/Streaming/Adaptive/Custom)
- **Auto-Populate Bone Mapping** - Automatically detects skeleton types (Metahuman, Mixamo, Daz, etc.)
- **Custom Bone Overrides** - Manual fine-tuning for bone mappings
- **Extended Skeleton Support** - VrmVMC node now works with Metahuman, Mixamo, Daz Genesis 8, and custom rigs

**All other VRM4U features** (MToon materials, spring bones, retargeting, etc.) are from the original plugin by ruyo.

## Quick Links

- [[Installation]] - How to set up this fork
- [[Getting Started]] - Step-by-step guide for using extended skeleton support
- [[Performance Configuration]] - Update mode settings
- [[Troubleshooting]] - Common issues and solutions

## Resources

- [Original VRM4U Documentation](https://ruyo.github.io/VRM4U/)
- [XR Animator GitHub](https://github.com/ButzYung/SystemAnimatorOnline)
- [VMC Protocol Info](https://protocol.vmc.info/)