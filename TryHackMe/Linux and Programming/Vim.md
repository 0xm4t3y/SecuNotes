#linux #programming 

# Must Known Stuff  

`:w` write
`:q` quit
`:q!` quit without saving
`dd` deletes the whole line
`dw` deletes the next word
`de` deletes the next word as well valamiert
`D` deletes the line after the cursor
`w` moves a word
`b` goes back a word
`A` jumps to the end of the line
`0` jumps  to the beginning of the file
`r` replaces
`ce` deletes a word and sets insert mode
`G` to move the bottom of the file
`gg` to move to the top of the file
`%` press on { e.g. and it will go to its other }
`:s/<word>/<word change to>` changes a word 
`:s/<word>/<w change to>/g` globally changes every word from the line
`:%s/<>/<>` changes every word from that file to the wanted
`:!<command>` allows you to run a cli command 
`v` SELECTS AN AREA
`ctrl v` SELECTS A cucc
`V` SELECTS A LINE
`:w <filename>` saves a copied area to a file (good for tests)
`:r <filename>` to paste the file (about the selection) back
`o` to go a line under and goes into insert mode
`O` to go above to the line and goes into insert mode
`i` insert mode before the word
`a` insert mode after the word
`R` to replace multiple characters
`y` COPIES (YANKS) A HIGHLITED AREA
`yw` COPIES A LETTER
`:set ic` ignorcase, ignores high and low case
`:set is` insearch, looks after partial matches
`:set hls` highlights all matching phrases
`:e <filename>` opens another file which you set
`yy` COPIES A WHOLE LINE