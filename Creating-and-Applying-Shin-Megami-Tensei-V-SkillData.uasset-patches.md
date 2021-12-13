This tutorial will walk you through how to use the tool to generate a JSON representation of a file, as well as apply the patches to get completed files. This will assume you have already dumped SMTV from your cartridge using nxdumptool and extracted the files from its pakchunk0-Switch.pak.

The following directories used by this guide will be different depending on where you put your files.
- EXTRACTED_DIR: the directory you extracted your game files to. Should contain an Engine folder and a Project folder.
- JSON_DIR: the directory you are going to use to store the JSON files.
- PATCH_DIR: the directory you want to store your JSON patches.
- BUILD_DIR: the directory you want your final patched files to be stored.

## Getting the JSON Representation

Execute the following command to generate a JSON file for SkillData.uasset. This file contains gameplay behavior for your skills.
```
./SMTTools.exe SMTV extract_json EXTRACTED_DIR\Project\Content\Blueprints\Gamedata\BinTable\Battle\Skill\SkillData.uasset JSON_DIR
```
This command will create a SkillData.uasset.json file in your JSON_DIR. You can browse through it to see what behaviors the tool could determine for each skill, which will be stored in the ParsedFromBinary/MyFmtData(0) object.

For example, if you wanted to know how Wind Dracostrike is defined, you can look at the entry for its ID ("ID": 181), which shows it's a StrBased Force skill with 200 power.

## Making a patch

Let's decide to make Megidolaon hit 4 to 10 times and apply Mirage the enemy. Megidolaon has ID 75, so we can start there.

SMTTools applies changes using the [JSON Patch format](http://jsonpatch.com/). If you're unfamiliar, it's a format we can use to create a change set that will modify only the parts we want of another JSON file.

Start by creating a text file in PATCH_DIR/Project/Content/Blueprints/Gamedata/BinTable/Battle/Skill named SkillData.uasset.patch.json. It must follow this naming convention (binary file we want to patch + .patch.json). Make sure it doesn't have the .txt extension if that was added automatically.

In this file we can enter the following

```
[
  // Megidolaon
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/MinHitCount", "value": 4 },
```

This defines the first patch operation. // Megidolaon is just a comment to make it easier to read. The path is a little long, but right now all that we need to worry about is the very end. **74** is the index of the skill we're changing (Megidolaon is 75, but since the table is indexed at 0, all indexes are 1 less than their ID), **MinHitCount** is the skill's property, and **4** is the value we are setting it to.

Continue by adding the following line:

```
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/MaxHitCount", "value": 10 },
```

Same as before, but we replace the **MaxHitCount** instead. Finally, add the following lines:

```
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/IsMirage",    "value": true },
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/AilmentAcc",  "value": 100 },
]
```

This time we had to add two properties. **IsMirage** says it applies the mirage ailment. **AilmentAcc** is the accuracy of the ailment part of the effect. Since Megidolaon had no ailments before, this was 0%, so we instead set it to **100**, which makes testing easier.

In total, our patch looks like this:

```
[
  // Megidolaon
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/MinHitCount", "value": 4 },
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/MaxHitCount", "value": 10 },
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/IsMirage",    "value": true },
  { "op": "replace", "path": "/Data/ParsedFromBinary/MyFmtData(0)/Entries/0/Fields/0/Entries/74/AilmentAcc",  "value": 100 },
]
```

## Applying the patch

Now that we've made a patch with the right file name in the right directory, we can patch the game's files to make our mod files. Run the following command for your directories:

```
./SMTTools.exe SMTV apply_patches EXTRACTED_DIR PATCH_DIR BUILD_DIR
```

This should print "Patched file Project\Content\Blueprints\Gamedata\BinTable\Battle\Skill\SkillData.uasset"
At this point if you check your BUILD_DIR you can find your newly patched files. Now all that's left is to pack it up at test it in game, which [ShrineFox explains in this tutorial](https://shrinefox.com/news/smtv-modding-has-begun/).


