1. Open the game in the emulator (this downloads the existing achievements and code notes from the server).
2. Create a new file for the game: `mario3.txt`
3. Add the standard header:
```
// Super Mario Bros. 3
// #ID = 1995
```
5. Save the file and open it from RATools (using the `Compile Achievements` menu option)
* As the file is empty, no achievements will actually be compiled, but you should see the list of achievements that were found on the server. You can click on any of them and select the `Core` tab to view the achievement definition and related code notes for each condition.
6. Select the `Dump Published` menu option, then the file you created (or enter another filename if desired).
* This will populate the specified file with all of the published (core) achievements for the game.
7. Open the newly created text file. Modify one of the achievements:
```
TODO: example
```
8. Switch back to RATools. If you overwrote the first file, you can use `Refresh Current` to recompile the script, or you can use `Compile Achievements` to select the alternate file you created.
9. All of the achievements should now have a 'G' next to their name to indicate that they were generated from the processed script file. 
10. The modified achievement should have a red 'C*' next to its name indicating that the generated value differs from the Core version.
11. Right+click on the modified achievement and select `Update Local`, which will write the generated achievement to the "1995-User.txt" file, which the emulator uses for `Local Achievement` development.
12. In the emulator, refresh the user achievements for the game. Depending on your toolkit version, you could use the `Refresh from Disk` button or reload the game from the `Recent` menu.
* The modified generated achievement should appear in the `Local Achievements` list.
* The other generated achievements will not appear in the `Local Achievements` list unless you also `Update Local` for them.
13. Activate the achievement in `Local Achievements` and test it.
* If it is not behaving correctly, you should modify the script, recompile it, update local, refresh the emulator, and try again. Repeat as many times as necessary.
14. Once you feel the changes are correct, view the achievement in RATools and update the original achievement (in `Core`) with the modifications.
* Unfortunately, RATools does not currently support writing the updated achievement directly to the server, and there's no way to update the local `Core` list without committing to server.
* This is actually preferred so we can do another round of testing before committing.
15. Activate the modified achievement in `Core` and test it.
* If it is not behaving correctly, make sure the definition matches the values in RATools.
* If they do match, return to step 13.
16. Once the achievement is functioning correctly in `Core`, commit it to the server.