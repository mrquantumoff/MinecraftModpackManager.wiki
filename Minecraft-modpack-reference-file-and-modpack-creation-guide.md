# Reference file
* To create a reference file you need to create a file that ends in ``.mcmodpackref``
* Reference file is actually a json file that contains two rows
  - name
  - downloadUrl
* ``name`` needs to be a name for your minecraft modpack folder that can be used as a folder name in windows/UNIX (GNU+Linux/macOS). More detailed at [microsoft's docs](https://docs.microsoft.com/en-us/rest/api/storageservices/naming-and-referencing-shares--directories--files--and-metadata#directory-and-file-names)
* ``downloadUrl`` must be a valid url to a ``.zip`` archive

In the end an example manifest looks like this 
```json
{
"name": "MyPack",
"downloadUrl": "https://downloads.bultek.com.ua/mymodpack.zip"
}
```

# Modpack packaging guide
* Just archive all the mods IN your mods/any other directory (NOT THE DIRECTORY ITSELF) into a ``.zip`` archive.