## Is Ryzen Desktop supported?
Because most Desktop motherboards have possibilities to properly tweak all limits, this project does focus on mobile platforms with limited BIOS options.

Please use your BIOS or Ryzen Master. If both do not work for you, have a look on [ZenStates](https://github.com/irusanov/ZenStates) or [ZenStates-Linux](https://github.com/irusanov/ZenStates-Linux) these are focused on Desktop support.

If you have a good reason to not use ZenStates, please tell us. Compelling reasons could convince us to spend time porting something over from ZenStates to RyzenAdj.

## Undervolting Support?
We didn't found any ways to change voltage on mobile platforms so far.

## Does it keep the values after restart?
No, during boot factory settings gets applied.

## Why do I lose my values even without restart?
Some users reported that the settings of RyzenAdj aren't constant. The power limits will be pulled back to 15W or some other values after some time.

Well, that's not a problem with RyzenAdj itself but probably your ACPI table or EC or AMD SMU itself. Since the RyzenAdj is doing basically identical with what DSDT injection did. There must be something that is fighting against your adjustments.

## Temperature or Power limit does not work
Check if your limit got applied by inspect the PTable values.
- Windows: use the monitor checkbox on [Renoir-Mobile-Tuning](https://github.com/sbski/Renoir-Mobile-Tuning)
- Linux: [ryzen_smu](https://gitlab.com/leogx9r/ryzen_smu) has a [scripts/monitor_cpu.py](https://gitlab.com/leogx9r/ryzen_smu/-/blob/master/scripts/monitor_cpu.py) but you may need to change it a bit to find the values referenced in our descriptions. Here is the offset of all referenced values [SystemMonitor.cs](https://github.com/sbski/Renoir-Mobile-Tuning/blob/master/renoir_tuning_utility/renoir_tuning_utility/SystemMonitor.cs)

If your custom limit value is reported in PTable, but it shows that current value is below custom limit definition
- you maybe hitting other limits reported by PTable
- or you are hitting hidden limits which are not reported by PTable 
- Maybe ACPI/EC is pulling the limit. Probably ACPI edit or other hacks can disable this limit. But we don't cover these types of hacks here.

If your custom limit value is not shown in the PTable
- your command did not work because it is not supported by your device
- or value got already overwritten by something else

## Would it be possible to add fan control functionality?
Well that's out of our scope.

Different platforms have their own ways to control fans, we don't want to adopt thousands of platforms.
RyzenAdj intends to be utility to adjust CPU power management settings.

You may check nbfc and other tools.

## Would it be possible to reset values without restart?
No, because we can not read out the default values. Default values get set during boot process via BIOS. But anything can overwrite these values like for example when you change to battery power some values already get overwritten.

It is only possible to read the current limits from PTable, but we don't care about monitoring right now. Which means we don't have any PTable implementation at all. But even if we would have it, PTable is not enough for a reset feature because:
- PTable does not have values for all adjustment options
- risk is high that some options does not work on all possible plattforms, so reset will always be an incomplete which raises wrong expectations by the user
- PTable does exist in multiple versions, readout errors could lead into setting wrong. Or more clearly setting random values totally uncontrolled by the user which could harm your system even more.

For limit monitoring we would suggest to checkout [Renoir-Mobile-Tuning](https://github.com/sbski/Renoir-Mobile-Tuning) you can use this to write down your old limits as well. But it is more easy to just restart your system to apply default values.

## Error Message pcilib: sysfs_write: write failed: Operation not permitted
Try to turn off secure boot.

## Error Message WinRing0 Err: 0x2 Unable to get PCI Obj
You need to run ryzenAdj as administrator because accessing PCI isn't allowed in user mode
If you're already running as administrator, check if you have enabled Windows Defender> Device Security > Core Isolation > Memory Integrity because ryzenadj doesn't work with this enabled for some users.

## Error Message Unable to init ryzenadj, check permission
This message is used for all kinds of initialization errors. Please try to fix it by going through the solution descriptions of the other error messages.