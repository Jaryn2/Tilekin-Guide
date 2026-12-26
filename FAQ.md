# Frequently asked questions

**Do I need Unity?** Yes. Studio runs in the Unity Editor. You can use exported images in other applications. There is no standalone editor.

**Do I need an AI account?** No. Tile generation uses local procedural algorithms. AI assistance was used during development. The generator does not send your drawings to a model.

**Which version should I install?** Use the matching Unity 6000.3 or 6000.7 package. For the live test branch paste `https://github.com/Jaryn2/Tilekin-Studio.git?path=/package` into Package Manager. Append `#stable` for the stable branch. Never install both a package and the editable Assets copy in the same project.

**The menu is missing.** Wait for compilation. Resolve Console errors and check that Sprite, Tilemap Editor, Tilemap Extras and the Audio module are installed. The tested Tilemap Extras releases are 6.0.3 for Unity 6000.3 and 10.0.2 for 6000.7.

**Why is the brush still?** A solid fill may have identical frames. Use Find a moving tile, check the Tilemap animation rate and paint the generated tile from its palette. A PNG alone cannot animate. Preview animations in Scene controls editor playback.

**Can I use Tiled or Godot?** Export the compact exchange atlas with TSX or TRES. Keep the resource and Atlas.png together. Godot receives a static atlas of all frames. Unity collision, custom rules and weather scripts stay in Unity.

**Where are my drafts?** Guided and Advanced share a draft. Classic stays independent after transfer. Use Home → Projects → History and save permanent assets in your Unity project. Back up before downgrading.

**Are the examples gameplay templates?** They contain terrain, a camera, palettes and design assets. The built-in Playtest simulator stays in the Editor. Verify movement and physics with your own player controller.

**Can I use exported tiles without Tilekin?** Choose Unity Standard for fixed pieces or PNG for artwork. The animated Standard variant still needs Unity Tilemap Extras. A native map keeps its Tilekin dependencies until you replace its references. Check [removal and recovery](Troubleshooting.md) first.

**How do I report an issue?** Open Help → Review diagnostics. Remove private details before copying and use the [public support form](https://github.com/Jaryn2/Tilekin-Guide/issues/new/choose).
