[[https://github.com/kgazcurra/EventManagerWiki/blob/master/bright_logo.png|alt=ProLibrary]]

EventManager is a tool that helps to ensure communication between the elements on your game logic. In other words, it makes it easier to notify key events to your GameObjects. 

For example, when the game is over, you want to notify every enemy to stop attacking the player. With EventManager, you can simply trigger the event "OnGameOver" and every element in the game that is subscribed to this event (in this case, the enemies) will be notified of such event and react accordingly.

EventManager isn't just a library of code that provides the functions to do this, but also provides an easy-to-use user interface to configure such events.

-------

ProLibrary is a collection of scripts including [Extensions](https://github.com/kgazcurra/ProLibraryWiki/wiki/Extensions), common [Data Structures](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures), [Pathfinding algorithms](https://github.com/kgazcurra/ProLibraryWiki/wiki/Pathfinding), [Managers](https://github.com/kgazcurra/ProLibraryWiki/wiki/Managers) and [Utilities](https://github.com/kgazcurra/ProLibraryWiki/wiki/Utilities) that were designed to make your work _easier_ and _faster_.

## Getting Started
Just after purchasing ProLibrary in the Asset Store you should be prompted to download and import the Asset and then the following dialog will appear:

[[https://github.com/kgazcurra/ProLibraryWiki/blob/master/importing.PNG|alt=Importing ProLibrary]]

As seen above, it is no more than a single file, so as long as you import that it is ok. I recommend you to not change the location of the library for precaution.

After the import is done, you'll see the Unity Editor loading the library and after a few seconds you'll be ready to begin using ProLibrary by just importing the namespace of the script you want to use, like this:

```c#
using KennethDevelops.ProLibrary.DataStructures;
```

Check the other pages in this wiki to see examples about how to use the library properly.

## Support

If you have encountered any issues with ProLibrary please contact me at kennethdevelops+support@gmail.com

Please be kind enough to explain the issue as best as you can. Images, gifs and/or video will also be appreciated if you think it could help to understand the problem.

For any other comment on this wiki or ProLibrary itself, feedback or any other kind of suggestions you may have, please contact me at kennethdevelops+contact@gmail.com

## See Also

* [Unity User Manual - Using the Asset Store](https://docs.unity3d.com/Manual/AssetStore.html)
* [ProLibrary - Extensions](https://github.com/kgazcurra/ProLibraryWiki/wiki/Extensions)
* [ProLibrary - Data Structures](https://github.com/kgazcurra/ProLibraryWiki/wiki/Data-Structures)
* [ProLibrary - Pathfinding](https://github.com/kgazcurra/ProLibraryWiki/wiki/Pathfinding)
* [ProLibrary - Managers](https://github.com/kgazcurra/ProLibraryWiki/wiki/Managers)
* [ProLibrary - Utilities](https://github.com/kgazcurra/ProLibraryWiki/wiki/Utilities)
