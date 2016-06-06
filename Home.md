Welcome to the Advanced Optics wiki!
There isn't much to say just yet, so I'll just leave you with the current set of valid instructions & commands for PCode.

![Valid Instructions](http://i.imgur.com/XznAJBO.png)

Valid Commands:

    #if [token]
        If you give token:[token] as an argument to the executable, the next instruction will be compiled.
        Use it to eg. switch between debug code & release code.
    #def [symbol]
        Basically defines an alias for an address... The address is automatically assigned at the moment though,
        so you can't exactly use the feature to its full potential right now. Next release though...
    #precomp [code] [code] [code] [code]
        Lets you insert up to 8 bytes of raw, hand-coded *magic* manually without having the compiler trash the line.
        Probably only actually useful for creating tables of stuff though. Keep in mind that even if you only give
        one value, the compiler will still insert the full 8 bytes (missing numbers default to 0x0000).
    #string [destination] [char offset] "string"
        This one would probably be most useful when displaying stuff on a screen. "string" will be copied somewhere
        'round the end of memory, with each character having an added offset. The command itself will be replaced
        with: copy [destination] [string start addr] [string length - 1]