1. Open the game in the emulator (this downloads the existing achievements and code notes from the server).
    *  Note the Game ID (or get it from the web site)
2. Select the `New Script` menu option in RATools, then enter the `Game ID` and press `Search`.
    * This will populate the specified file with all of the published (core) achievements for the game.
3. Select one or more achievements to dump (all will be selected initially)
4. On the right side of the window are a list of addresses referenced in the selected achievements.
    * You can give any or all of them names. For each address associated to a name, a helper function will be generated
5. Press the `Create` button, enter a filename, and hit `Save`.
6. Open the newly created text file. Modify one of the achievements:
    ```
    achievement(
        title = "Dominated Grass Land", description = "Clear every stage and minigame in World 1", points = 10,
        id = 4217, badge = "04848", published = "12/28/2013 4:49:25 AM", modified = "12/28/2013 5:26:10 AM",
        trigger = bit7(0x007D04) == 1 && bit7(0x007D08) == 1 && bit3(0x007D08) == 1 && bit7(0x007D0A) == 1 && 
                  bit5(0x007D0A) == 1 && bit5(0x007D0C) == 1 && bit0(0x007D04) == 1 && bit0(0x007D08) == 1 && 
                  bit1(0x007D06) == 1 && 
                  byte(0x000727) == 0 && 
                  repeated(20, word(0x007DFC) == 10800) && word(0x007DFC) == 3879 && 
                  byte(0x000079) == 0 && byte(0x000075) == 0 && 
                  never(byte(0x000727) != 0)
    )
    ```
    Looking at the achievement in RATools helps decode the trigger. 
    The first 9 bit checks are the completion flags. 
    The byte check is the world. The repeated() + byte check are the end of world screen. 
    The next two bytes are coordiante checks, and the final never resets the repeated() hitcount if the player is completing a world other than the first.

    For demonstration purposes, let's simply remove everything but the world check and level 1 complete check:
    ```
    achievement(
        title = "Dominated Grass Land", description = "Clear every stage and minigame in World 1", points = 10,
        id = 4217, badge = "04848", published = "12/28/2013 4:49:25 AM", modified = "12/28/2013 5:26:10 AM",
        trigger = bit7(0x007D04) == 1 &&
                  byte(0x000727) == 0 
    )
    ```
7. Switch back to RATools. Use `Compile Achievements` to select the file you created. 
8. All of the achievements should now have a small empty circle to their left to indicate that they were generated from the processed script file, but do not exist in the Local achievements collection. If only dumped some of the achievements, the ones that aren't in the script will be slightly grayed out.
9. The modified achievement should have a half circle to its left indicating that the generated value differs from the Core version, an it does not exist in the Local achievements collection.
    * If you view the achievement, you'll see a side-by-side diff comparing the core implementation to the generated one.
    * The items on the left are were `Generated`. The items in the right are in `Core`. You should see a bunch of stuff in `Core` that isn't in `Generated` to reflect the requirements we removed.
10. Right+click on the modified achievement and select `Update Local`. This will write the generated achievement to the "1995-User.txt" file, which the emulator uses for `Local Achievement` development.
11. In the emulator, refresh the user achievements for the game. Depending on your toolkit version, you could use the `Refresh from Disk` button or reload the game from the `Recent` menu.
    * The modified generated achievement should appear in the `Local Achievements` list.
    * The other generated achievements will not appear in the `Local Achievements` list unless you also `Update Local` for them.
12. Activate the achievement in `Local Achievements` and test it.
    * With our modifications, it should trigger after completing stage 1-1. As this is a locally generated version of the achievement, you won't actually receive the points for completing it.
    * If it is not behaving correctly, you should modify the script, recompile it, update local, refresh the emulator, and try again. Repeat as many times as necessary.
13. Once you feel the changes are correct, view the achievement in RATools and update the original achievement (in `Core`) with the modifications.
    * **_NOTE_: Do not update the demo achievement in Core. This particular achievement is working correctly. The remaining steps are informational, and only apply if you're actually fixing a broken achievement!**
    * Unfortunately, RATools does not currently support writing the updated achievement directly to the server, and there is no way to update the local `Core` list without committing to server.
    * This is actually preferred so we can do another round of testing before committing.
14. Activate the modified achievement in `Core` and test it.
    * If it is not behaving correctly, make sure the definition matches the values in RATools.
    * If they do match, return to step 13.
15. Once the achievement is functioning correctly in `Core`, commit it to the server.