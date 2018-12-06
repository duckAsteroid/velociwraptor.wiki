You can define your own templates quite easily, ultimately velociwraptor expects a directory called `template` to contain
your template files.

## File/Folder Naming

Each file and directory in the template are copied to the target.

The file/directory name can include [JMTE](https://github.com/DJCordhose/jmte) markup. 

As an example you could have a file (or folder) named: `some-${user.name}.txt` which would include the value of the `user.name` property in the resulting file.

If the resulting filename (after the template has been applied) is either empty, or not legal (on the target filesystem) it is skipped from further processing.

Therefore if you wish to make a file or directory optional (i.e. only copy when a template variable is present and has data) then you can use the pattern: `${if address}my-file.txt{end}`. This results in an empty value (no file/folder copied) when the variable `address` is not defined. You can also supply alternatives such as: `${if address}has-address{else}no-address{end}`.

## File Content
File content is processed as if it were a [JMTE](https://github.com/DJCordhose/jmte) template so all manner of complex syntax is possible.