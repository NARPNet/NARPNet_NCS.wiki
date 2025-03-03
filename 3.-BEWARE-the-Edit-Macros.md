Some of the macros call up a text editor to edit the data files in the `files`
dir.  This is entirely optional and the text editor to be used is defined by the
end user's operating system and personal preferences.  So, you will have to
tweak this macro for your environment.  Here are some caveats based on my
experiences playing with it.

First, FLDIGI is prone to crash when calling external programs with its `EXEC`
macro if `EXEC` isn't called exactly right. So, until you get it tweaked right, be
prepared to FLDIGI to crash when you click the button.  If it crashes you can
lose any unsaved changes to your macro files or config (ask me how I know).
FLDIGI seems to like some programs and despise others and I haven't delved into
why.  I don't think the `EXEC` macro was intended to launch text editors, but
you can make it work and it really does make editing the data files much easier
when you don't have to open the filesystem browser and navigate to where the
files are.

In Windows, `notepad.exe` seems to work fine for a single file like the NWOTW.
However, AFAIK, you can't specify multiple filenames on the notepad command
line. For bringing up a tabbed editor with all the NCS data files in it, I have
found that Visual Studio Code works great on both Windows and Linux (on Linux,
install the .deb/.rpm package from the vscode site, not the flatpack -- it must
have /usr/bin/code). It's free, based on open source (like Chrome vs Chromium),
and it's a great editor.  I would rather specify an editor that comes by default
on the OS, but couldn't find a built-in, multi-tabbed editor that FLDIGI was
happy with. Perhaps more work can be put into this.