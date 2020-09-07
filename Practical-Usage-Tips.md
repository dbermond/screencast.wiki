## Rationale
Of course you can use **screencast** by just typing the command at a terminal window, and finish the recording by pressing the **q** key on it. But this is not too much productive, specially if you use the same recording settings and make many videos.

Is there a better way to use **screencast** other than manually typing the commands at a terminal window?

A better approach would be to bind keyboard hotkeys to predefined **screencast** commands, allowing recordings to be a fast and no-typing experience. But a direct hotkey binding would make the **screencast** output to be not displayed, since it would not be running in a proper terminal window. Also, you would need to send a terminate/kill signal to finish recording because there would be no terminal window to press the **q** key.

So, using keyboard hotkeys with **screencast** can be useful. But how could we use keyboard hotkeys to start **screencast** recordings while still displaying the terminal output and also have the ability to press the **q** key to finish?

## A possible solution

The utility [`xdotool`](https://www.semicomplete.com/projects/xdotool/) can help to do this job. It can send commands to be typed in opened windows and also send keystrokes, **working even if the target terminal window is minimized to the taskbar or inactive**. In this way, we can use keyboard hotkeys, while retaining the terminal output and the ability to send **q** keystroke to finish, with the convenience of hiding the terminal output from the recorded video.

Here is an example using Plasma desktop and the Konsole terminal application with the bash shell:

1) create a shell script file with this:
    - a `xdotool` command to make the `sc` script (shown in step 2) to be executed in an opened Konsole terminal window
    - a `xdotool` command to send the **q** keystroke to an opened Konsole terminal window
    - name this file `scxdo`, make it executable (`chmod a+x`) and put it in your `PATH` (for convenience, here it is created as accepting `-s` option to start recording and `-f` option to finish recording)

```
#!/bin/sh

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

Now, suppose that your hotkey bindings to start and finish recordings are Ctrl+F2 and Ctrl+F3 respectively:
- open a Konsole terminal window (it works even with a minimized and inactive Konsole window)
- press Ctrl+F2 to start recording with your predefined **screencast** command from the `sc` file
- press Ctrl+F3 to finish recording

## Notes
 - for using other terminal applications, change `': bash'` in `search --name` (step 1) to something else that matches your terminal.
 - you can have multiple predefined **screencast** recording settings with this approach, each one linked to a different hotkey. Just create more *case* clauses in script from step 1, create more auxiliary scripts like the one in step 2 and create more keyboard hotkeys in your Desktop Environment.
 - `xdotool` has also the `type` command to send complete commands directly. It may work for you / your Desktop Environment, but it does not work for me. To be honest, it works, but only if the Konsole window is active/focused, which is not desired in most recording situations. It does not work with the Konsole window minimized or inactive. Anyway, if you use it, modify the script in step 1 to use it and do not use the auxiliary script from step 2. The solution presented here uses an auxiliary script and the `xdotool` `key` command as a hack for it to work properly.