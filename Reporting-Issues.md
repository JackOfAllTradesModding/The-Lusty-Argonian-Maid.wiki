So, you've downloaded the Lusty Argonian Mod and started it up. Maybe your Dragonborn has slain Alduin and me some vigilants at level 80, maybe you've used Alternate Start and literally spawned in the Sleeping Giant Inn. Either way, you've gone to set out on this (non)adventure and something has gone horribly wrong. Maybe your face is an eldritch nightmare, maybe the cultists just never showed up, maybe Vigilant Kassen simply refused to speak to you* but the point is you've come across an issue. 

# What can you do?
There are a few ways to go about resolving this but this is going to be the most helpful to yourself and to the people trying to help, because we do want you to be able to enjoy this mod to the fullest, a lot of work has gone into it.

So follow these Steps:

# 1. Enable Debug Logging
This is going to be the most important. Since 0.1.0 Feliks has made _extensive_ use of tracelogs to enable detection of issues in the execution of this mod.

## 1.a. Enable Papyrus Logging
There's actually two kinds of logs that need to be enabled, the papyrus engine's logging, and logging for the mod itself.
To enable Papyrus logging navigate to `Libraries\Documents\My Games\Skyrim\Skyrim.ini` (note that if you are using a mod manager there may be better solutions, for example, Mod Organizer maintains ini settings by profile in the ini configurator)\
And locate the [Papyrus] section. Next you need to set bLoadDebugInformation, bEnableTrace, and bEnableLogging to true to allow this, which should leave the section looking like the below.\
`[Papyrus]`\
`bEnableLogging=1`\
`bEnableTrace=1`\
`bLoadDebugInformation=1`

## 1.b. Enable LAM Logging
As stated above there is a separate step to enabling logging for this mod specifically (otherwise certain portions would generate large amounts of log spam, creating large files and interfering with debugging other mods). However, it is much simpler. Once in game open the console by pressing the tilde key (\`/~ on American Keyboards) and entering:\
`Set LAM_TraceLogging to 1`\
 and press enter. Done!

# 2 Reproduce the Issue
This is a very important step, be sure the issue can be reliably redone, especially now with logging enabled, so that you can provide more information about the cause/circumstances and give us an idea of what to look for in the logs.

# 3 Collect the Logs
Now that you've generated logs of the issue occurring it's important to get this information so it can be used. The General Papyrus Logs are stored in `Libraries\Documents\My Games\Skyrim\Logs\Script` and the specific logs are stored in `Libraries\Documents\My Games\Skyrim\Logs\Script\User`. These logs are stored as Papyrus.X.log and LAM_Log.X.log where X is a number, lower representing newer. Collect whichever of these contain the issue occurring.

## 3.a Prepare Load Orders
95% of the time Load Orders are not actually helpful to debug issues with mods, however there is a small chance it may be requested during the process of looking at your logs and issue. It likely will not be needed (Feliks has been modding and crashing Skyrim since November of 2011, he can identify most problematic mods (if any) by the papyrus log entries) but if it is be prepared to provide it quickly. Most mod managers have a simple way of exporting a .txt file with this information. Also, be certain your Load Order matches what was being used when you created the logs, if you're embarrassed by _certain_ mods in your list, know that Feliks has likely installed them himself at some point and if the logs and list don't match it's going to lead to false assumptions and more judgement than if you'd just been helpful.

# 4 Report this issue to Feliks
Now for arguably the most important step, actually letting us know what the problem is. There are a few ways to go about this but the best ways are going to be sending Feliks a message on Discord with any information you have about it and the logs attached, or creating an issue here on the Github, which should be a thing any user can do. I would prefer issues be created through Github so I can easily track them but understand not everyone uses Github or will be easy to contact via issue comments so Discord messages may be preferrable to many users.