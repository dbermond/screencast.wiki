- [Rationale](#rationale)
- [Using `xdotool`](#using-xdotool)
- [Using named pipes](#using-a-named-pipe-fifo)

## Rationale
Of course you can use **screencast** by just typing the command at a terminal window, and finish the recording by pressing the **q** key on it. But this is not too much productive, specially if you use the same recording settings and make many videos.

Is there a better way to use **screencast** other than manually typing the commands at a terminal window?

A better approach would be to bind keyboard hotkeys to predefined **screencast** commands, allowing recordings to be a fast and no-typing experience. But a direct hotkey binding would make the **screencast** output to be not displayed, since it would not be running in a proper terminal window. Also, there would be no terminal window opened for pressing the **q** key to finish the recording.

So, using keyboard hotkeys with **screencast** can be useful, but not directly as we have seen. The following sections will present methods for
using keyboard hotkeys with **screencast**.

## Using `xdotool`

The [`xdotool`](https://www.semicomplete.com/projects/xdotool/) utility can send commands to be typed in opened windows and also send keystrokes, **working even if the target terminal window is minimized to the taskbar or inactive**. In this way, we can use keyboard hotkeys, while retaining the terminal output and the ability to send a **q** keystroke to finish, with the convenience of hiding the terminal output from the recorded video.

Here is an example using Plasma desktop and the Konsole terminal application with the bash shell:

1) create a shell script file with this:
    - a `xdotool` command to make the `sc` script (shown in step 2) to be executed in an opened Konsole terminal window
    - a `xdotool` command to send the **q** keystroke to an opened Konsole terminal window
    - name this file `scxdo`, make it executable (`chmod a+x`) and put it in your `PATH` (for convenience, here it is created as accepting `-s` option to start recording and `-f` option to finish recording)

```
#!/bin/sh

# scxdo - send screencast commands to a konsole terminal window
#
# Copyright (c) 2015-2020 Daniel Bermond < gmail.com: danielbermond >
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 2 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.

if [ "$#" -ne '1' ] 
then
    printf '%s\n' "error: invalid usage (please use one argument: '-s' or '-f')"
    exit 1
fi

while getopts :sf FLAG
do
    case "$FLAG" in
        # start screencast recording (send command to terminal window)
        s)
            # using xdotool 'key' command + auxiliary script from step 2 is a hack
            # (see notes bellow)
            for key in s c 0xFF0D
            do
                xdotool search --name ': bash' key --delay 0 --clearmodifiers "$key"
            done
            ;;
        # finish screencast recording (send 'q' keystroke to terminal window)
        f)
            xdotool search search --name ': sc' key --delay 0 --clearmodifiers q
            ;;
        *)
            printf '%s\n' "error: invalid option '${FLAG}'"
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"
```

2) create an auxiliary shell script file with your desired **screencast** command. Name this file `sc`, make it executable (`chmod a+x`) and put it in your `PATH`. This is actually a hack to make it work on most systems. See notes bellow.
```
#!/bin/sh

screencast -p 200,234 -s 1280x720 -m 1.5 -w www.mysitehere.com -g optipng -u -o /home/user/Videos
```

3) create two keyboard hotkeys in `System Settings` -> `Shortcuts` -> `Custom Shortcuts` -> `<right click>` -> `New` -> `Global Shortcut` -> `Command/URL`:
    - one for start recording, using the command `scxdo -s`
    - one for finish recording, using the command `scxdo -f`

That's it. Ready to go!

Now, suppose that your hotkey bindings to start and finish recording are Ctrl+F2 and Ctrl+F3 respectively:
- open a Konsole terminal window (it works even with a minimized and inactive Konsole window)
- press Ctrl+F2 to start recording with your predefined **screencast** command from the `sc` file
- press Ctrl+F3 to finish recording

### Notes about the `xdotool` method
 - for using other terminal applications, change `': bash'` in `search --name` (step 1) to something else that matches your terminal.
 - you can have multiple predefined **screencast** recording settings with this approach, each one linked to a different hotkey. Just create more *case* clauses in script from step 1, create more auxiliary scripts like the one in step 2 and create more keyboard hotkeys in your Desktop Environment.
 - `xdotool` has also the `type` command to send complete commands directly. It may work for you / your Desktop Environment, but it does not work for me. To be honest, it works, but only if the Konsole window is active/focused, which is not desired in most recording situations. It does not work with the Konsole window minimized or inactive. Anyway, if you use it, modify the script in step 1 to use it and do not use the auxiliary script from step 2. The solution presented here uses an auxiliary script and the `xdotool` `key` command as a hack for it to work properly.

## Using a named pipe (FIFO)

Named pipes can be used for communication between processes. Differently from the [`xdotool` method](#using-xdotool), it allows to create keyboard hotkeys without the need of an opened terminal window. The **screencast** log can still be seen through a log file.

Here is an example on how this can be done. It involves the creation of 2 shell script files.

1) The first shell script is basically for _a)_ creating the named pipe and _b)_ making **screencast** _listen_ to it. It will be used to initialize/de-initialize the FIFO. Name it accordingly to `sc-init-fifo`, make it executable (`chmod a+x`) and put it in your `PATH`. The following script will toggle the FIFO state between ON (initialize) and OFF (de-initialize) each time it's run. Desktop notifications will be automatically shown when having `notify-send` installed. The FIFO file and the log file can be changed by the `SCFIFO` and `SCLOG` environment variables (defaults to `{HOME}/.scfifo` and `${HOME}/sclog.txt` respectively).

```
#!/bin/sh

# sc-init-fifo - initialize/de-initialize a FIFO for screencast
#
# Copyright (c) 2020 Daniel Bermond < gmail.com: danielbermond >
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 2 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.

SCFIFO="${SCFIFO:-"${HOME}/.scfifo"}"
SCLOG="${SCLOG:-"${HOME}/sclog.txt"}"

expire_time_short='1700'  # expire time for short notifications
expire_time_normal='3000' # expire time for normal notifications
expire_time_long='5000'   # expire time for long notifications

cleanup() {
    if [ -p "$SCFIFO" ]
    then
        rm -f "$SCFIFO"
        printf '%s\n' "${0##*/}: FIFO '${SCFIFO}' removed"
        notify 'normal' "$expire_time_normal" 'FIFO removed'
    fi
}

notify() {
    if [ "$notifications" = 'true' ]
    then
        notify-send --urgency="$1" --expire-time="$2" screencast "$3"
    fi
}

trap 'cleanup' EXIT HUP INT QUIT ABRT TERM # signal handling

if command -v notify-send >/dev/null 2>&1
then
    notifications='true'
fi

if [ -p "$SCFIFO" ]
then
    sc_init_pids="$(ps -A | awk "!/awk|^[[:space:]]*${$}/" |
        awk "BEGIN { ORS=\" \" } /${0##*/}/ { print \$1 }")"
    
    for pid in ${sc_init_pids% }
    do
        if ps -p "$pid" >/dev/null 2>&1
        then
            kill -s KILL "$pid"
        fi
    done
    
    exit 0
else
    if ! mkfifo "$SCFIFO"
    then
        msg="error while creating fifo '${SCFIFO}'"
        printf '%s\n' "${0##*/}: ${msg}"
        notify 'critical' "$expire_time_long" "$msg"
        exit 1
    fi

    printf '%s\n' "${0##*/}: FIFO '${SCFIFO}' initialized"
    notify 'normal' "$expire_time_short" 'FIFO initialized'
    
    screencast -u "$@" < "$SCFIFO" > "$SCLOG" 2>&1
fi
```

2) The second shell script if for sending data to _a)_ start and _b)_ finish recording through the named pipe. Name it accordingly to `sc-control-fifo`, make it executable (`chmod a+x`) and put it in your `PATH`. The following script will start the recording by `sc-control-fifo start` and finish the screencast by `sc-control-fifo quit`. Desktop notifications will be automatically shown when having `notify-send` installed. The FIFO file can be changed by the `SCFIFO` environment variable (defaults to `{HOME}/.scfifo`). **Note:** running the `quit` command without firstly running `start` will cause **screencast** to start and stop immediately after starting.

```
#!/bin/sh

# sc-control-fifo - send data to a FIFO for interacting with screencast
#
# Copyright (c) 2020 Daniel Bermond < gmail.com: danielbermond >
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 2 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.

SCFIFO="${SCFIFO:-"${HOME}/.scfifo"}"

show_usage() {
    cat <<- __EOF__
		Usage: ${0##*/} <command>
		For further help run '${0##*/} help'
__EOF__
}

show_help() {
    cat <<- __EOF__
		screencast FIFO controller - Copyright (c) 2020-$(date +%Y) Daniel Bermond
		https://github.com/dbermond/screencast/
		
		Usage: ${0##*/} <command>
		
		Commands:
		  help    this help screen
		  start   start screencast recording
		  quit    finish screencast recording (aliases: finish, stop)
		
		note: the FIFO file can be setted with the SCFIFO environmet variable
		      (defaults to '${HOME}/.scfifo')
		
		note: running the 'quit' command without firstly running 'start' will
		      cause screencast to start and stop immediately after starting.
__EOF__
}

check_fifo() {
    if [ ! -p "$SCFIFO" ]
    then
        msg="no FIFO at '${SCFIFO}' to interact with"
        printf '%s\n' "${0##*/}: ${msg}"
        
        if command -v notify-send >/dev/null 2>&1
        then
            notify-send --urgency='critical' --expire-time='5000' screencast "$msg"
        fi
        
        exit 1
    fi
}

if [ "$#" -ne '1' ]
then
    show_usage
    exit 0
fi

case "$1" in
    help)
        show_help
        ;;
    # start screencast recording
    start)
        check_fifo
        printf '' > "$SCFIFO"
        ;;
    # finish screencast recording
    quit|finish|stop)
        check_fifo
        printf '%s' 'q' > "$SCFIFO"
        ;;
    *)
        printf '%s\n' "${0##*/}: invalid command '${1}'"
        show_usage
        exit 1
esac
```

3) create three keyboard hotkeys in your desktop environment:
  - one for toggling the FIFO state between ON (initialize) and OFF (de-initialize), using the command `sc-init-fifo`
  - one for start recording, using the command `sc-control-fifo start`
  - one for finish recording, using the command `sc-control-fifo quit`

That's it. Ready to go!

Now, suppose that your hotkey bindings to init, start and finish recording are Ctrl+F4, Ctrl+F2 and Ctrl+F3 respectively:
  - press Ctrl+F4 to initialize the FIFO (press again to de-initialize if you changed your mind and decided not to record)
  - press Ctrl+F2 to start recording with your predefined **screencast** command from the `sc-init-fifo` file
  - press Ctrl+F3 to finish recording

### Notes about the named pipe method
  - in the `sc-init-fifo` script (step 1), change the line `screencast -u "$@" < "$SCFIFO" > "$SCLOG" 2>&1` to match your desired **screencast** command. If you don't want a log file, disable it by removing `> "$SCLOG" 2>&1` from this line. This script will accept **screencast** options due to the use of `"$@"`.
