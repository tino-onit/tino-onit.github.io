---
title: "Linux-Commands-pt2"
date: 2023-08-21 10:00:00 -700
categories: [Linux]
tags: [linux, cmd, server, snippet, bash]    #TAG names should always be lowercase
---

# Linux Commands

These are some useful Linux commands that I find myself using over and over. This list consists of some fun things I find useful for me, while working.

__In order to not have an endless page of content, see the related pages__

[Linux-Commands-pt1](https://tino-onit.github.io/posts/Linux-Commands-pt1/)

### Custom Bash prompt

I got this from one of my favorite content creators, Jay over at [Learn Linux.tv](https://www.learnlinux.tv). I made a slight change to the prompt

Create a new file in your home dir, something like `~/.bash_prompt` and enter the below text

```bash
BRACKET_COLOR="\[\033[38;5;35m\]"
CLOCK_COLOR="\[\033[38;5;35m\]"
JOB_COLOR="\[\033[38;5;33m\]"
USER_COLOR="\[\033[38;5;33m\]"
PATH_COLOR="\[\033[38;5;33m\]"
LINE_BOTTOM="\342\224\200"
LINE_BOTTOM_CORNER="\342\224\224"
LINE_COLOR="\[\033[38;5;248m\]"
LINE_STRAIGHT="\342\224\200"
LINE_UPPER_CORNER="\342\224\214"
END_CHARACTER="|"

tty -s && export PS1="$LINE_COLOR$LINE_UPPER_CORNER$LINE_STRAIGHT$LINE_STRAIGHT$BRACKET_COLOR[$CLOCK_COLO>
```

Save the file. Then open up your bashrc file `~/.bashrc` and put the following at the end of it

```bash
source ~/.bash_prompt
```

Than, just reload your shell

```bash
. ~/.bashrc
```

Alternatively, I've also used the ZSH shell and installed [oh-my-zsh](https://ohmyz.sh/) to make it more productive.

### Get the forecast

Did you know you can get the forecast from your CLI?

```bash
curl wttr.in
```

Will output something like 

```bash
-> % curl wttr.in
Weather report: Manhattan, New York, United States

       .-.      Rain
      (   ).    +73(77) °F
     (___(__)   ↖ 8 mph
    ‚‘‚‘‚‘‚‘    3 mi
    ‚’‚’‚’‚’    0.4 in

```

Plus the forecast for the next 3 days. 

## Useful Linux Security Commands

A few useful Linux commands to help check system activity, identify potential security issues, and review system settings.

### Check open ports and running services

Lists open network ports and the processes that use them. Useful for identifying unexpected services listening on the network.

```bash
sudo ss -tulpn
```

**Example:** Check whether an unexpected application is listening on port 8080.

### Review recent login activity

Shows recent user login sessions, including usernames, login times, and source addresses.

```bash
last
```

**Example:** Check whether an unfamiliar IP address has recently logged in to the server.

### Check failed login attempts

Displays failed login attempts. This can help identify brute-force attacks or unauthorized access attempts.

```bash
sudo lastb
```

**Example:** Look for repeated failed SSH logins from the same IP address.

### Review SSH login logs

Displays logs from the SSH service. Useful for investigating successful connections, failed authentication, and other SSH activity.

```bash
sudo journalctl -u ssh
```

**Example:** Investigate SSH login activity during a suspected unauthorized access attempt.

>Some Linux distributions use `sshd` instead of `ssh` as the service name.
{: .prompt-note }

### Find SUID files

Searches the system for files with the SUID permission. These files run with the permissions of their owner, which can create security risks if misconfigured.

```bash
find / -perm -4000 2>/dev/null
```

**Example:** Look for unexpected SUID files that could allow users to gain elevated privileges.

### 6. Check firewall status

Displays the current status and rules for the UFW firewall.

```bash
sudo ufw status
```

**Example:** Verify that the firewall is active and that only the required ports are allowed.

### 7. Check password expiration

Displays password aging information for a user, including the last password change and expiration settings.

```bash
sudo chage -l username
```

**Example:** Check whether an account has an expired password or is approaching its password expiration date.

### 8. Find processes using high CPU

Lists running processes and sorts them by CPU usage, with the highest usage shown first.

```bash
ps aux --sort=-%cpu | head
```

**Example:** Investigate an unfamiliar process that is consuming an unusually high amount of CPU.


-eof-