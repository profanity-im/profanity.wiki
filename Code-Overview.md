This page gives an overview of the code base, the various modules and their responsibilities.

## The main loop

Everything in Profanity happens within a simple loop. When you run:

```
profanity
```

The `main()` function is called in:

```
src/main.c
```

At the end of `main()`, a call is made to `prof_run()` which can be found in:

```
src/profanity.c
```

At time of writing, this function is as follows:

```c

void
prof_run(const int disable_tls, char *log_level, char *account_name)
{
    _init(disable_tls, log_level);
    _connect_default(account_name);
    ui_update();

    log_info("Starting main event loop");

    char *line = NULL;
    while(cont) {
        log_stderr_handler();
        _check_autoaway();

        line = ui_readline();
        if (line) {
            ProfWin *window = wins_get_current();
            cont = cmd_process_input(window, line);
            free(line);
            line = NULL;
        } else {
            cont = TRUE;
        }

#ifdef HAVE_LIBOTR
        otr_poll();
#endif
        notify_remind();
        jabber_process_events(10);
        ui_update();
    }
}
```

The important sequence of events in the main loop are:

* Check if the user entered a line (`ui_readline()` at `src/ui/core.c`).
* If they did, attempt to process the input (`cmd_process_input()` at `src/command.c`).
* Check for and handle any incoming XMPP events (`jabber_process_events()` at `src/xmpp/connection.c`).
* Refresh the UI (`ui_update()` at `src/ui/core.c`).
* Loop


