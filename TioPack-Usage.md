# Supported command line switches:

* /C<n> sets the compression level to <n> (which can be 0 to 9)
* /Q
* /R Recursive mode
* /V

# General Usage:

    TioPack.exe [/C<n>|/Q|/R|/V] output.dat <files...>

# Example:

    TioPack.exe /R data.dat data\*.*

Will pack everything in data into data.dat (recursive). Note that the paths in the data file will also contain the data\ prefix.