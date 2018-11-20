Welcome to the smillertr8/soundconverter wiki!

The intent of my fork is to add the capability to only overwrite an exiting output file if the input file is newer than the output.

Here is the use case.

Imagine you have a large music collection of .flac files.  As many players (like cars) only recognize .mp3 files, you have used soundconverter to clone+convert all your .flac into medium quality .mp3 files.  Soundconverter works wonderfully for this.

But say you have replaced a single file to fix a glitch, or simply fixed a typo in the metadata.  
Presently, soundconverter wants to reconvert every file.  I want to add the ability to skip files that don't need to be processed.

That is, if there is an existing output file, soundconverter will only convert if the timestamp on the input file is newer than the timestamp on the output file.

There are several ways this could be done.

One way would be to filter the files as they are added to the input list.  If a given file is to be excluded, it would not be added to the list.  However, if a user subsequently updated the preferences to change the output file format, the up-front check is no longer valid.

I think a better way is to filter at conversion time.  Before commencing a conversion, examine the file and determine what to do based on a new global preference.

0) add a new versioned file (present behaviour - to be removed)
1) overwrite always
2) overwrite if source newer
3) skip it
4) ask me

I don't like the current observed behaviour of adding a new, versioned file name.  (e.g. mysong.mp3, mysong (1).mp3, mysong (2).mp3)  This leaves a mess in the destination directory.  

