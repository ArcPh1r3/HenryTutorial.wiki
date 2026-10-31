Henry's jank way of loading item displays was to grab all the prefabs from the someone's body so we can apply them to our Item Display Rule Set.  
These prefabs are no longer being held on the body. Who knew not having reference to every item in the game when loading would speed up load times like crazy? Wow!

Anyways, if your character existed before the 1.5.0 (Hallowed Concepts DLC) update, the template was depending on those body references and will no longer work. Luckily, in that time, the community has developed a much better way to both work with and load item displays.  

Now's a good time to move to that

## Do not just use CharacterFixer
CharacterFixer is a mod that will horribly bloat your game load times in order to fix old survivors by immediately loading all items and display prefabs into memory so they can be used the old way. Again, this is terrible for game load times, and we should very much move past that item display method.

## IDRSJsonLoader
We will be using the mods [IDRSJsonLoader](https://thunderstore.io/c/riskofrain2/p/KingEnderBrine/IDRSJsonLoader/) and [Item Display Placement Helper](https://thunderstore.io/c/riskofrain2/p/KingEnderBrine/ItemDisplayPlacementHelper/) by KingEnderBrine.

These mods allow you to export a survivor's item displays as a `.idrsjson` file. It also automatically loads these files and applies them to your body.

## How to migrate
Now that we understand not to just use CharacterFixer, we will still use it temporarily to restore your old item displays.

1. Download [CharacterFixer](https://thunderstore.io/c/riskofrain2/p/score/CharacterFixer/)
2. Download the mods [IDRSJsonLoader](https://thunderstore.io/c/riskofrain2/p/KingEnderBrine/IDRSJsonLoader/) and [Item Display Placement Helper](https://thunderstore.io/c/riskofrain2/p/KingEnderBrine/ItemDisplayPlacementHelper/) by KingEnderBrine.
3. Build your mod, loading your character's item displays like they were normally being loaded before and run the game
4. At the Title Screen, press f2 to open the Item Display Placement Helper (IDPH)
5. Load your character and click this button  
    <img width="300" alt="the export button on the far right of the little row of buttons" src="https://github.com/user-attachments/assets/e13992e4-de22-4ac6-a59f-d8442dc0d751" />
6. Click the three dots to export your .idrsjson

That's it!  
Have that .idrsjson file anywhere in your mod folder, and IDRSJsonLoader will load it and apply to your characterbody.

7. remove the old item display code. You can in your survivor script delete this line or set it to null: 
    ```cs
    public override ItemDisplaysBase itemDisplays => HenryItemDisplays();
    ```