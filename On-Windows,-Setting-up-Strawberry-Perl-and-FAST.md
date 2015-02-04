#Download and Install Strawberry Perl#

http://strawberryperl.com/

#Running Perl in the provided command line#

Strawberry Perl provides a replacement command line for Windows' built-in `cmd.exe`.  This is `Perl (Command Line)` under the Strawberry Perl folder in the Start Menu.

Even in Strawberry Perl's own command line, system-wide environmental variables may lead to problems and confusion.  Running `perl` or `perl.exe` in this command line may refer to a different Perl installation that Strawberry Perl's own interpreter.  Check `perl -v` or `perl.exe -v` to verify version.

This is not the Perl interpreter intended to be used:

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST>perl -v

    This is perl, v5.8.8 built for msys

    Copyright 1987-2006, Larry Wall

    Perl may be copied only under the terms of either the Artistic License or the
    GNU General Public License, which may be found in the Perl 5 source kit.

    Complete documentation for Perl, including FAQ lists, should be found on
    this system using "man perl" or "perldoc perl".  If you have access to the
    Internet, point your browser at http://www.perl.org/, the Perl Home Page.

The origin of this old Perl interpreter can be found with this command:

    for %i in (perl.exe) do @echo.   %~$PATH:i

This trick exists because Windows XP does not have an equivalent to Unix's `which` command.  Note that searching for `perl` will not yield the same result.  The command line provides the convenience of calling executables while omitting the '.exe' suffix.  However, the suffix needs to be included in this short batch script, or alternatively, reg-exp must be used.

Explanation: http://stackoverflow.com/a/304441

In this case, the outdated Perl interpreter was packaged with Git:

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST> for %i in (perl.e
    xe) do @echo.   %~$PATH:i
         C:\Program Files\Git\bin\perl.exe

Find the intended Perl interpreter in your Strawberry Perl installation.  Use a `*` wildcard to find all `perl` executables in the Path:

    for %i in (perl*) do @echo.   %~$PATH:i

    C:\Strawberry\perl\bin>    for %i in (perl*) do @echo.   %~$PATH:i
       C:\Program Files\Git\bin\perl.exe
       C:\Strawberry\perl\bin\perl5.20.1.exe
       C:\Strawberry\perl\bin\perl520.dll
       C:\Strawberry\perl\bin\perlbug.bat
       C:\Strawberry\perl\bin\perldoc
       C:\Strawberry\perl\bin\perldoc.bat
       C:\Strawberry\perl\bin\perlglob.bat
       C:\Strawberry\perl\bin\perlglob.exe
       C:\Strawberry\perl\bin\perlivp.bat
       C:\Strawberry\perl\bin\perlthanks.bat
       C:\Strawberry\perl\bin\perltidy
       C:\Strawberry\perl\bin\perltidy.bat

`perl5.20.1.exe` looks promising.

Alternatively, go to Strawberry Perl's files and search for the executable manually.
Typically, Strawberry Perl's executables can be found in `C:\Strawberry\perl\bin`.

    C:\>cd C:\Strawberry\perl\bin

    C:\Strawberry\perl\bin>ls perl*
    perl.exe        perlbug.bat  perlglob.bat  perlthanks.bat
    perl5.20.1.exe  perldoc      perlglob.exe  perltidy
    perl520.dll     perldoc.bat  perlivp.bat   perltidy.bat

Look at your Path with `PATH`:

    C:\Strawberry\perl\bin>PATH
    PATH=C:\Program Files\NVIDIA Corporation\PhysX\Common;C:\WINDOWS\system32;C:\WIN
    DOWS;C:\WINDOWS\System32\Wbem;C:\Program Files\QuickTime\QTSystem\;C:\WINDOWS\sy
    stem32\WindowsPowerShell\v1.0;C:\Program Files\GnuWin32\bin\;C:\Program Files\em
    acs-24.3\bin;C:\Program Files\Git\bin\;C:\Program Files\ClustalW2\;C:\Strawberry
    \c\bin;C:\Strawberry\perl\site\bin;C:\Strawberry\perl\bin

The installation of Strawberry Perl did add its directory to the Path, but at the end of the Path, so Strawberry Perl's executables have been preempted by Git's Perl, in a different folder.

There is more than one way to edit the Path (http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/).

Without fixing the Path, you can run the more-specifically named Perl executable you've found.  In this case, the executable is named `perl5.20.1.exe`.  Its containing directory exists in the path, and this executable's name is unlikely to be preempted by a different Perl installation.

Version is correct, but note that Strawberry Perl isn't referenced in the output.

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST>perl5.20.1 -v

    This is perl 5, version 20, subversion 1 (v5.20.1) built for MSWin32-x86-multi-t
    hread-64int

    Copyright 1987-2014, Larry Wall

    Perl may be copied only under the terms of either the Artistic License or the
    GNU General Public License, which may be found in the Perl 5 source kit.

    Complete documentation for Perl, including FAQ lists, should be found on
    this system using "man perl" or "perldoc perl".  If you have access to the
    Internet, point your browser at http://www.perl.org/, the Perl Home Page.

You can prove that the executable used belongs to Strawberry Perl with our pseudo-`which` command:

    for %i in (perl5.20.1.exe) do @echo.   %~$PATH:i

    C:\Strawberry\perl\bin>    for %i in (perl5.20.1.exe) do @echo.   %~$PATH:i
       C:\Strawberry\perl\bin\perl5.20.1.exe


Now we can use Strawberry Perl's interpreter to make FAST.

#Windows-specific Installation, with Strawberry Perl's interpreter#

Use the up-to-date Strawberry Perl interpreter found earlier.  In this case, it is `perl5.20.1`.

Strawberry Perl provides the `dmake` command in place of GNU `make`.

Back in the FAST directory:

1. `perl5.20.1 Makefile.PL`
2. `dmake`
3. `dmake test`
4. `dmake install`

#Acquiring Missing Dependencies#

You may find missing Perl modules that FAST is dependent on, during these steps.

Sample output:

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST>perl5.20.1 Makefil
    e.PL
    Warning: prerequisite Bit::Vector 0 not found.
    Warning: prerequisite Devel::Size 0 not found.
    Warning: prerequisite List::Gen 0 not found.
    Warning: prerequisite Sort::Key 0 not found.
    Warning: prerequisite Sort::MergeSort 0 not found.
    Warning: prerequisite Test::Script::Run 0 not found.
    Generating a dmake-style Makefile
    Writing Makefile for FAST
    Writing MYMETA.yml and MYMETA.json



Explanation: http://stackoverflow.com/questions/6643939/installing-modules-using-strawberry-perl

Note that running `cpan` or `cpanm` in the command line to fix dependencies may lead to the same confusion as earlier; the `cpan` and `cpanm` commands may belong to a different Perl installation.  `perl5.20.1 -MCPAN -e shell` opens the CPAN shell and ensures you are working within the Strawberry Perl installation.

A firewall may prevent CPAN from working, giving errors like this:

    cpan> install Sort::Key
    Fetching with LWP:
    http://cpan.strawberryperl.com/modules/03modlist.data.gz
    LWP failed with code[500] message[Can't connect to cpan.strawberryperl.com:80]
    Warning: no success downloading 'C:\STRAWB~1\cpan\sources\modules\03modlist.data
    .gz.tmp4324'. Giving up on it.
    Fetching with LWP:
    http://www.cpan.org/modules/03modlist.data.gz
    LWP failed with code[500] message[Can't connect to www.cpan.org:80]
    Warning: no success downloading 'C:\STRAWB~1\cpan\sources\modules\03modlist.data
    .gz.tmp4324'. Giving up on it.
    Fetching with LWP:
    http://www.cpan.org/modules/03modlist.data.gz
    LWP failed with code[500] message[Can't connect to www.cpan.org:80]

This firewall may be a hardware firewall on the network, or it may be a software firewall like Symantec or McAfee on your own computer.  Check that software firewalls are not blocking CPAN.

Explanation: http://stackoverflow.com/questions/6611382/how-to-install-module-strawberry-perl-issues

In my own case, the problem was not resolved until a software firewall was disabled and the CPAN shell's configuration subsequently reset: http://stackoverflow.com/a/26211596/1007926




