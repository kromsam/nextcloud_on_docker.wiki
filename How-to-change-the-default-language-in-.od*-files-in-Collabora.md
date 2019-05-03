After you installed Collabora and chose the dictionaries you want to use for your office suite you'll maybe run in the problem that the default language for a new odt, ods or odp file still is German.

This can be easily fixed.

1. First, SFTP into the machine where your Nextcloud is on.
2. Open the following folder: `{{ nextcloud_base_dir }}/www/core/templates/filetemplates`.
3. In this folder you'll find the template files `template.odt`, `template.ods` and `template.odp`.
4. Now you'll have to open these one by one files in a preferred document processor (like LibreOffice).
5. Change the language in the file to your preferred language and save it.
6. Upload the updated template files to the `filetemplates` folder.

Every newly created .od* file will now use your chosen language by default.