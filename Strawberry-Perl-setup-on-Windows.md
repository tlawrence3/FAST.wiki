#Download and Install#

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

In this case, the Perl interpreter was packaged with Git:

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST> for %i in (perl.e
    xe) do @echo.   %~$PATH:i
         C:\Program Files\Git\bin\perl.exe

aoeuaoeu

    C:\Documents and Settings\Peter\My Documents\ardell_2014\FAST>perl5.20.1 -v

    This is perl 5, version 20, subversion 1 (v5.20.1) built for MSWin32-x86-multi-t
    hread-64int

    Copyright 1987-2014, Larry Wall

    Perl may be copied only under the terms of either the Artistic License or the
    GNU General Public License, which may be found in the Perl 5 source kit.

    Complete documentation for Perl, including FAQ lists, should be found on
    this system using "man perl" or "perldoc perl".  If you have access to the
    Internet, point your browser at http://www.perl.org/, the Perl Home Page.

