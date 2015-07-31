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

# Modules (directories)

## Commands

All code related to running user entered commands, for example `/who`.

Location: `src/command`
* `src/command/command.c` - Command definitions, and autocompletion rules.
* `src/command/commands.c` - Command implementation functions

## Configuration

Code related to looking up and storing information in configuration files.

Location: `src/config`
* `src/config/account.c` - Data structure representing an account.
* `src/config/accounts.c` - Access to the `accounts` config file.
* `src/config/preferences.c` - Access to the `profrc` config file.
* `src/config/theme.c` - Access to themes.

## Events

Work in progress.  The intention is to move all events that could involve a plugin hook into this directory.  Currently only a small number of functions have been moved here.

Location: `src/event`
* `src/event/client_events.c` - Events initiated by Profanity, e.g. connecting, or sending a message.
* `src/event/server_events.c` - Events received from the XMPP server, e.g. an incoming message.
* `src/event/ui_events.c` - User Interface events, e.g. opening a new chat window.

## Off The Record Encryption

Code to deal with OTR encryption using the `libotr` library.  Hides the different library version API's from the core Profanity code.

Location: `src/otr`

## OpenPGP Encryption

Code to handle PGP encryption.

Location: `src/pgp`

## Common Tools

Basic utility functions and common code such as autocomplete implementation.

Location: `src/tools`

## User Interface

All User Interface code, input handling, window rendering etc.

Location: `src/ui`
* `src/buffer.c` - Buffer of all output, used for redrawing the UI on resize.
* `src/console.c` - Display functions for the console window.
* `src/core.c` - Display functions for most other operations involving the main window area.
* `src/inputwin.c` - Functions to handle the input window (where the user types).
* `src/notifier.c` - Desktop notification functions.
* `src/occupantswin.c` - Functions for rendering the Occupants panel in chat rooms.
* `src/rosterwin.c` - Functions for rendering the Roster panel in the console window.
* `src/statusbar.c` - Drawing the status bar (above the input line).
* `src/titlebar.c` - Drawing the title bar (the top line).
* `src/window.c` - Data structures representing different window types and functions to manipulate them.



