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

Execute `ryzenAdj --info` from time to time to check if your limits are still in place.

## Temperature or Power limit does not work
Check if your limit got applied by inspect the power metric table values
- `ryzenAdj --info`

If your custom limit value is reported in PMTable, but it shows that the actual value is below your custom limit definition
- you maybe hitting other limits reported by PMTable, run a benchmark and execute `ryzenAdj --info` during peak load to check which limit is holding you back
- or you are hitting hidden limits which are not reported by PMTable
- Maybe ACPI/EC is pulling the limit. Probably ACPI edit or other hacks can disable this limit. But we don't cover these types of hacks here.

If your custom limit value is not shown in the PMTable
- your command did not work because it is not supported by your device
- or value got already overwritten by something else

## Would it be possible to add fan control functionality?
Well that's out of our scope.

Different platforms have their own ways to control fans, we don't want to adopt thousands of platforms.
RyzenAdj intends to be utility to adjust CPU power management settings.

You may check nbfc and other tools.

## Would it be possible to reset values without restart?
No because we don't know if something did already change the limits. You can output the actual limits with `ryzenAdj --info`
It is not possible to read the real default values. Default values get set during boot process via BIOS. But anything can overwrite these values like for example when you change to battery power some values already get overwritten.

It is only possible to read the actual limits from PMTable. But we will not implement any kind of automatic reset functionality because:
- PMTable does not have values for all adjustment options
- a reset function raises wrong expectations by the user. There is always a risk that some option does not work on all possible platforms, so reset will always be incomplete, 
- PMTable does exist in multiple versions, readout errors could lead into wrong resets. Or more clearly setting random values totally uncontrolled by the user which could harm your system even more.

It is more easy to just restart your system to apply default values. Or just run `ryzenAdj --info` before adjusting anything and write down what values are default.

We did include python examples for PM Table monitoring as well.

## Error Message pcilib: sysfs_write: write failed: Operation not permitted
Try to turn off secure boot.

## Error Message WinRing0 Err: 0x2 Unable to get PCI Obj
You need to run ryzenAdj as administrator because accessing PCI isn't allowed in user mode
If you're already running as administrator, check if you have enabled Windows Defender> Device Security > Core Isolation > Memory Integrity because ryzenadj doesn't work with this enabled for some users.

## Error Message Unable to init ryzenadj, check permission
This message is used for all kinds of initialization errors. Please try to fix it by going through the solution descriptions of the other error messages.