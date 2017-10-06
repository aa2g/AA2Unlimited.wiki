## To extract pp2 files

First of all, the editor/game **must be running** for this to work, ie click the launch button first, then navigate back to launcher window `Console` tab.

Then you need to load pp2util module:

```
require 'pp2util'
```

Then select files you want to extract:

```
pp2match 'mask'
```

Mask is a lua pattern matched internal filelist of all pp2s loaded. It's similiar to regexes, wildcards are `.*`, not just `*`. But typically just knowing part of the filename will suffice, like so:

```
pp2match 'ppfilename.pp/somefileinpp.suffix'
pp2match 'jg2p01_00_hexa_u.pp'
```

Will select all contents of pp file packed in pp2. You can narrow the selection to some particular contents, too:

```
pp2match 'jg2p01_00_hexa_u.pp/.*tga'
```

Will select only tgas in that file. If you're ok with what is selected, type:

```
pp2dump()
```

And it will save the files which were selected in *last* ```pp2match()``` command.