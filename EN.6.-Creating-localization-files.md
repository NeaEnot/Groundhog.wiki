When the application is launched for the first time, it will automatically generate an English localization file (along the path `{Application Folder}\storage\Languages\English.lng`). This is a regular text file that can be edited using text editors such as Notepad, Notepad++, etc. You can use it as a template to create your own localization.

The file contains a dictionary in the Key=Value format. The values should be edited. There may also be comments in the file - these are lines starting with the `#` character. The value with the Culture key (in English.lng, this is the `Culture=en-US` string) is used to format the date.

After creating the localization file, it should be placed in the folder `{Application Folder}\storage\Languages`, and it will be available for use in the application.

If you create a localization file for a new language, please contact me via telegram at the link https://t.me/nea_enot so that I can add it to the public repository of localizations.