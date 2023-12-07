The project was created for its own needs, at the moment all the goals have been achieved and further development by the developer is not planned, except for bug fixes. If you want to improve the project, then there are several ideas where you should direct your efforts.

## New Cloud Storage Implementations

To implement cloud storage, you need to implement the interface `Core.Interfaces.Network.INetworkLogic`, as well as `Core.Interfaces.Network.IBackupLogic`, if you plan to support backup.

You can add support for any cloud service you know. And if you, like me, are a pervert, then not only of the cloud (look at the NetworkVk and NetworkTelegram projects).

Ideally, you should add the ability to switch between different implementations, and make them plug-ins themselves.

## IOS

In the [General Information article](https://github.com/NeaEnot/Groundhog/wiki/EN.1.-General-information), as a side note, it was noted that the iOS app has never been tested or even launched. If you have the opportunity, it makes sense to correct this omission.

## Backup

At the moment, backups are not deleted automatically, and in theory, potentially, they can clutter up memory. It would be nice to add a logic for deleting them, as well as flexible settings for this process.

## Others

If you have any ideas for improving the project, you can discuss them with me in telegram via the link https://t.me/nea_enot. However, this is absolutely not necessary.