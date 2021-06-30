# [tools.gather](https://gitlab.unimelb.edu.au/lab-keast-osborne-release/ViNERS/-/blob/master/+tools/gather.m)

`LIST = tools.gather(SOURCE,PATTERN)`

Recursively search the folders specified by SOURCE for files matching `PATTERN`; return these files as LIST. if PATTERN is a function handle, recursively apply that function handle to the files in SOURCE and every subdirectory of SOURCE (no direct output will be generated). 

Source may be: 
- a TABLE containing 'subject' (and optionally 'sample')
- a STRUCT containing 'name' and 'folder' (see [dir](https://au.mathworks.com/help/matlab/ref/dir.html))
- a STRING path or [tools.file](file.m) path, input to [dir()](https://au.mathworks.com/help/matlab/ref/dir.html)

this is similar to (and in many cases can be replaced with) a call like `dir([tools.file('~\primary\') '/**/' PATTERN ])`

`tools.gather` is part of package [+tools](../Tools/Overview)

