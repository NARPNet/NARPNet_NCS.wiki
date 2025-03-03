# The Macro Files

To use these macro files, you really need to tell FLDIGI to show the 48 macros
with *View / View/Hide 48 macros*.  This will show all 48 macro buttons.

These files are likely to change but here is a basic description of what's there
right now.

* `NARPNet_NCS.mdf`: the main NARPNet NCS macro file.  
  * The green buttons on the left are numbered in order of the flow of the net.  
  * The red buttons in the middle are general "operator" functions (i.e., not
  necessarily NCS).  
  * The blue buttons on the right are things that don't transmit anything.  They
  just configure things and such.

* `NARPNet_OP.mdf`: So far this is just the NCS file with the NCS stuff deleted.
It's just there in case the participants of the net want a macro file to make it
easier to check-in, send traffic and stuff.

# The Data Files

The data files are in the `files` dir and are used by the NCS macros for
information that changes from net to net.  They are transmitted verbatim without
any macro tag replacements.

* `CHECKINS.txt`: This is the most important and most used file.  It contains
the check-ins that the NCS has seen so far.  It is where the NCS records the
check-ins as the net progresses.  The file is transmitted in full in `Ck-ins
Call` (to ACK early check-ins) and in `Ck-in Roster` (to list of all the
check-ins at the end of the net). I believe that it was suggested in the AmRRON
macros that this file not be saved or archived in any way because it contains
FCC call signs which are personally identifying information.  We should probably
handle the check-in data carefully for privacy reasons.

* `NCS_REMARKS.txt`: This is transmitted in the preamble to the net (`START.2`).
The idea is that the NCS might have an announcement or other info to contribute.
Another reason is so that there will be something to make the net a little
different each week. SEEN uses quotations with a blurb of explanation, etc. Or,
it could be a short commentary on current events, etc.  Whatever the individual
NCS thinks is appropriate.

* `NCS_CLOSING.txt`: This is similar to `NCS_REMARKS.txt` and is transmitted in
the closing of the net.  This is the individual NCS's personal way of signing
off.  Some of the AmRRON NCS's have colorful and humorous ways of signing off.
Having a variety of NCS operators with different personalities also helps keep
the net from seeming cold and stagnant.

* `NCS_TFC.txt`: This is a list of files that the NCS will transmit to the net.
It is filled out in advance before each net.  It is used in the `NCS_TFC` macro.

* `AmCON_Level.txt`: The current AmRRON level from the AmRRON home page.  It is
a nod in support of AmRRON.  Easy to get and update.  Doesn't change much.  Not
sure if this will stay a part of the net or not.

* `NWOTW.txt`: not used in the NCS macros because we decided in discussions that
we would not implement NWOTW in the NARPNet Digital Net.  But this file is used
in the `AmR Checkin` utility macro to make AmRRON check-ins more convenient for
operators.  There is also a `Edit NWOTW` macro that brings up the file in a text
editor to make it easy to change (see below on the [edit
macros](#the-edit-macros)).

# The Setup Files 

There are two setup files that perform the same function on Windows and Linux:
`setup.bat` (Windows) and `setup.sh` (Linux).

The idea is that you copy the NARPNet_NCS dir to where you want to store your
macros (like in your `fldigi.files/macros` dir) and then run the setup script.
You can double click it from your file manager. All it does is fix the file
paths in the macro files to match your macro location through simple string
replacement based on the location of the setup script. This is necessary because
FLDIGI seems to want to want the full path to the file.  There does not seem to
be a default dir for relative paths except for the current working directory of
the running FLDIGI executable.

The setup files are there to eliminate, as much as possible, the need to
manually edit the macros.  Hopefully this will make it easier on regular folks
who aren't accustomed to doing this sort of stuff.
