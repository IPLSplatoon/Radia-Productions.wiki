# Streamer's Guide

## Set yourself not to show up on comms command

To set it so that you **do not** show up on the `!mic` command you can run the following command
```
!commentators set_no_show true
```

To set it so that you do show up on the `!mic` command you can run 
```
!commentators set_no_show false
```

## Disabling personal alerts
When you join a voice channel and do not have a profile set or have `no show` set to true, the bot will alert you to an issue.

To avoid getting these alerts run:
```
!commentators set_no_alert true
```

To receive alerts again run:
```
!commentators set_no_alert false
```

## Setting Tournament name and bracket information 

### Set tournament name
To set the tournament name run the following
```
!info tournamentname {The tournament name}
```
*No need to any `"` if the tournament name has spaces*

### Set bracket link

```
!info bracketlink {Link(s) to bracket}
```

### View Command Info
If you want to see what information is show on the `!mic` and `!bracket` command you can run

```
!info display
```

## Refresh Voice channel info
If the command for `!mic` is displaying the incorrect information you can run the following command to force a reset
```
!voice refreshcomms
```

