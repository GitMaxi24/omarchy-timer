# Omarchy Timer

This timer is a bar widget that gives you instant access to timers.

Set up to three timers at once. Customize your times using secs, mins, or hours.

You'll hear a familiar Casio watch tone when a timer is up.

This is my very first Git commit and Omarchy plugin.

## Install (one command)

Open a terminal on your Omarchy computer and paste this:

```sh
omarchy plugin add https://github.com/GitMaxi24/omarchy-timer.git --enable
```

Then **log out and log back in**. The timer's clock icon will appear in your top bar.

That's it!

## How to use it

1. Click the clock icon in the bar to open the timer.
2. Enter a time in seconds, minutes, or hours and start it.
3. While a timer runs, the bar shows the countdown. Click it to pause, resume, stop, or add another timer (up to three).
4. When time is up, you'll hear the alarm and get a notification.

## No sound?

The alarm uses the freedesktop sound theme. If you don't hear anything when a timer ends, install it:

```sh
sudo pacman -S sound-theme-freedesktop
```

## Other ways to install

If the one-command install doesn't work on your version of Omarchy, install it by hand:

```sh
git clone https://github.com/GitMaxi24/omarchy-timer.git ~/.config/omarchy/plugins/maxi.timer
omarchy-shell shell rescanPlugins
omarchy plugin enable maxi.timer --section right
```

Then log out and log back in.

## Move the timer in the bar

```sh
omarchy bar move maxi.timer --section center
```

Use `left`, `center`, or `right`.

## Update

```sh
git -C ~/.config/omarchy/plugins/maxi.timer pull
```

## Uninstall

```sh
omarchy plugin remove maxi.timer
```
