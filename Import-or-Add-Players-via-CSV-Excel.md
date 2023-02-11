# Import or Add Players via CSV/Excel

If you want to import players via CSV (or Excel) you need to have the file in a specific format. You can check example files here: [Examples](https://github.com/Sharpdeveloper/TXM/tree/master/Examples)

The columns must have the following order:
1. First Name
2. Last Name
3. Nickname
4. Team
5. Faction
6. X if paid
7. X if list was given
8. X if the player has a won bye
9. Squad list

You can leave some columns empty if you don't need that data. But the Columns must exist.

To create a CSV file via Excel (or Numbers etc.) you can specify .csv when saving the file. The file can be separated by ',' or ';'.

## Notes for Import

When you import a tournament via CSV the file name will be the tournament name: For example "Battle for Yavin.csv" will be "Battle for Yavin".

## Notes for adding Player / Information

If you want to add player or specific information to a t3-import the file must have the format as explained above. 

During the add TXM will try to match the nickname from the csv with that from t3. If no-one is found it tries to match Name + Firstname. If again no-one ist found, this player will be added as a new player.

If a player is found the following information will be updated:
* Won bye
* List given (can be empty will be an X if the squad list is not empty)
* Squad list