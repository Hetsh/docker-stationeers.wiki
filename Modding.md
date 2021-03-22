# Modding
Due to the early stage of the game, modding a dedicated server is not yet final.
One way is to override the games `.xml` files:
```
docker run --mount /path/to/modded.xml:/var/lib/steam/linux32/steamapps/content/app_600760/depot_600762/rocketstation_DedicatedServer_Data/StreamingAssets/Data/original.xml:ro ...
```
To ensure compatibility with mods, you should always specify the image version `hetsh/stationeers:<manifest_id>` and only upgrade once all mods are compatible.