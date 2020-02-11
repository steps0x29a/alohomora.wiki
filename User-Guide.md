# User Guide

# Command line options
`alohomora` allows for a lot of command line options that are explained on this page. Accepted/evaluated options differ when running in client or server mode, so the two sections are separated.

In order to see a list of all currently supported command line options, run:

    ./alohomora --help

This will output the help screen:

    alohomora v0.4 [by Stefan 'steps0x29a' Matyba]
    
    Usage:
    
     ./alohomora --server --target <FILE> [options]
     ./alohomora --ip <IP> --port <PORT>
    
    SERVER MODE USAGE
    
      ./alohomora --server --target <FILE>
    
            Runs alohomora server on 0.0.0.0:29100 targeting <FILE>. The character set used
            to generate passwords will be 0123456789. Each password will be 8 characters
            long and each client will be tasked with 10.000 passwords per job.
    
    SERVER OPTIONS
    
      -i / --ip <IP>                Set the server's listen address. Defaults to 0.0.0.0.
    
      -p / --port <PORT>            Set the server's listen port. Defaults to 29100.
    
      -m / --mode <MODE>            Set the mode of operation. Default is 'WPA2'.
    
                                      Currently supported modes:
    
                                       - WPA2 [WPA2 handshake cracking] (default)
    
    
      -t / --target <PATH>          Set the cracking target (path to a file).
    
      -c / --charset <STRING>       Set the charset used for password generation. Default
                                    charset is '0123456789'.
     
      -o / --offset <NUM>           Set the password generation offset. Default value is 0. This
                                    can come in handy if, for example, you know that the first 3
                                    digits of a passphrase are '123' and you want to speed up
                                    the cracking process. Let's say that the passphrase is
                                    '123_____' (8 digits). Running alohomora with offset
                                    12300000 will significantly reduce the amount of passphrases
                                    required to try before succeeding. This works with letters
                                    and symbols as well, of course.
    
      -j / --jobsize <NUM>          Set the amount of passwords that each client should attempt
                                    in each job. Default value is 10.000. Use this if you have
                                    high or low performance clients in order to improve cracking
                                    speeds.
    
      -x / --timeout <SECONDS>      Set the timeout for jobs in seconds. Default timeout is 10
                                    minutes (600 seconds) After a job has been passed to a
                                    client, the timeout counter will start. If the client fails
                                    to finish the job within that timeframe, the server will
                                    deem the job lost and reschedule it.
    
      --queuesize <NUM>             Set the job generation backlog size. Default size is 50. You
                                    probably don't need to adjust it, but feel free to do so.
    
      --maxjobs <NUM>               Set the maximum amount of jobs to generate for the task at
                                    hand. Default value is 0 (= no limit). Depending on the
                                    passphrase to crack, A LOT of jobs can be generated over
                                    time. This option can limit this amount to a fixed number.
    
      --maxtime <SECONDS>           Set the maximum amount of seconds the server will be
                                    running. Default is 0 (= no limit). Maybe you want to give
                                    cracking a particular passphrase a shot, but computing time
                                    is limited. Set the server lifetime to e.g. 3600 (= 1 hour)
                                    for a quick go.
    
      --oX <FILE>                   Generate an XML report upon server termination (write it to
                                    FILE).
    
      --oJ <FILE>                   Generate a JSON report upon server termination (write it to
                                    FILE).
    
      --rest                        Enable alohomora's integrated REST server (highly
                                    experimental!). Default is disabled
    
      --restaddr <IP>               Make alohomora's integrated REST server listen on this
                                    address (highly experimental!). Default is 127.0.0.1
    
      --restport <PORT>             Make alohomora's integrated REST server listen on this port
                                    (highly experimental!). Default is 29101

      -f / --force-charset          Force charset, don't scramble and don't clean it up. This is
                                    useful if a server is restarted with a different offset 
                                    (scrambling and cleaning mess up the charset's order, so a lot
                                    of passwords might be lost if they are applied and the server 
                                    is restarted with a different offset)
    
    CLIENT MODE USAGE
    
      ./alohomora --ip <IP> --port <PORT>
    
            Runs alohomora client, connecting to <IP> on <PORT> and waiting for new jobs.
     
    CLIENT OPTIONS
    
      -i / --ip <IP>                Set the address the client should connect to.
    
      -p / --port <PORT>            Set the port to connect to. Defaults to 29100.

      -a / --attempts <PORT>        Set how often the client will try to connect to the server
                                    before giving up. The client will wait for 10 seconds after
                                    each try. Default value is 5.

## Server options



## Client options