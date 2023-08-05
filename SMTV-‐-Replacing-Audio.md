## Tools
[AtomENCD, ACBEditor, PES Sound File (Optional)](https://cdn.discordapp.com/attachments/878469784814096417/1137319474803003392/Tools.7z)

[unrealpak](https://cdn.discordapp.com/attachments/901222048288882749/1122762172171309146/unrealpak.7z)

[Unreal Model Viewer](https://www.gildor.org/en/projects/umodel#files)

AES key: 0x5B23532568E0C4E82F4ABC7B22BCAC3599006FD106D9CD8AACD1BD4393FFDC61

[Foobar's vgmstream component (Optional)](https://github.com/vgmstream/vgmstream/releases)

## Guide
1. With `umodel` extract the BGM packages from: `Game\Sound\CueSheet\BGM` to a folder;
1. Then copy `BGM.awb` located on `RomFS\Project\Content\Sound\Stream` to the same folder you extracted the packages;
1. You should now have a folder with `BGM.uasset`, `BGM.uexp` and `BGM.awb` inside;
1. Open `BGM.uexp` with `HxD Editor` then on the text part search for `@UTF`, should be near the start of the file;
1. Then select everything before `@UTF` and delete, you should now have a file that starts with `@UTF`;
1. Go to `file > save as…` and save as `BGM.acb`;
1. Now drag and drop `BGM.acb` on `ACBEditor.exe`;
1. A folder should be created with adx files, these are the sound files;
    * Use `Foobar2000` with the `vgmstream` component to be able to open adx files and listen them, otherwise use `PES Sound` to convert them to wav, if you want to listen them that way.
1. Now you can grab any music you may have on your computer, cut it, edit then save as wav;
1. Open `AtomENCD.exe`, load the file then change the settings, activate loop if you want your music to loop, `PES Sound` can do the same except for custom loop, by default it will loop the music when the music ends but if you want a custom loop:
    * You can use `Audacity` to get the loop timings;
    * Open `Audacity`, load the `.wav`, find where you think could be looped, then select the whole looping area;
    * Then on the bar below the timeline, on “selection”, open the drop down alongside the numbers and change it to “samples”;
    * On `AtomENCD` flip the switch to "Custom Loop";
    * Write the numbers on selection on "Start" and "End";
    * Close `Audacity`.
1. You can then change any settings* you want on `AtomENCD` except "Codec";
1. Now name your file the same as the file you want replaced and replace it*;
    >*Before doing so notice the file size of your music or voice file vs the game music you want replaced, I personally got issues (mainly with voice files can't remember if I got with music) on the past by using files bigger than the one I'm replacing, if you file is bigger you can change the settings on AtomENCD to reduce bitrate (to like 44000 or 32000), unless you go crazy low on bitrate you won't notice difference, or you can play with the quality settings.
1. Now drag the BGM folder to `ACBEditor.exe`;
1. Now open `BGM.acb` and `BGM.uexp` with HxD;
1. On the `.acb` file do a `Ctrl+A` and copy;
1. Click before `@UTF` and then `Ctrl+V`;
1. Now scroll down and select all the unchanged bytes until the very end, except the 8 last bytes `C1 83 2A 9E`;
1. Right click and fill with zeroes;
1. Save the `.uexp`, a bak should be created automatically;
1. Now create a mod folder structure on the emulators or ftp;
1. Transfer `BGM.awb` to `RomFS\Project\Content\Sound\Stream`;
1. Then create the pak directory anywhere for the `BGM.uasset` and `BGM.uexp` for example: `mod_name\Project\Content\Sound\CueSheet\BGM`;
1. Drag `mod_name` folder into the paking bat;
1. Install like any other mod.