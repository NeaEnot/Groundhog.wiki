## Connection string

The connection string is used to send data to the cloud and download it from the cloud (more information [here](https://github.com/NeaEnot/Groundhog/wiki/RU.5.-Синхронизация#загрузка-и-отправка)). Depending on the network logic implementation used, the connection string may contain a service token, paths, login/password, etc..

Each implementation of network logic uses its own connection string format. At the moment, the implementation via Yandex.Disk is used, so to use the network logic, you need a token of this service (for more information [here](https://yandex.ru/dev/disk/api/concepts/quickstart.html)) and the path to the file.

At the moment, the application uses two connection strings - for storage and for localizations. This may change in the future.

## Planning and optimization range

In the settings, you can set default values for the task planning range for each repetition mode and the optimization range (more information about the planning and optimization range [here](https://github.com/NeaEnot/Groundhog/wiki/EN.2.-Tasks#planning-and-optimization-range)).

## Color scheme

The application has the ability to customize the colors of the graphical interface elements.

## Language selection

The application supports various localizations (although I only made English and Russian ones). The localizations are located in the folder `{Application Folder}\storage\Languages` and have the format `.lng`. You can read about how to create your own localization in the corresponding article.

## Backup

You can set up automatic backup of data in local storage before downloading from the cloud and in the cloud before sending it there. You can read more about backup in the [article](https://github.com/NeaEnot/Groundhog/wiki/EN.5.-Synchronization#backup) on the network.