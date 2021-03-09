# CPU Family Support Matrix

* ✅ Supported
* ☑ Supported, but not tested, help needed
* ⚠ Supported, but no effect (some does at least change the PM Table reading)
* ⛔ Not Supported

|                         | Raven | Picasso | Dali | Renoir | Lucienne | Cezanne |
|-------------------------|----|----|----|----|----|----|
| stapm-limit             | ✅ | ✅ | ☑ | ✅ | ☑ | ☑ |
| fast-limit              | ✅ | ✅ | ☑ | ✅ | ☑ | ☑ |
| slow-limit              | ✅ | ✅ | ☑ | ✅ | ☑ | ☑ |
| slow-time               | ✅ | ✅ | ☑ | ✅ | ☑ | ☑ |
| stapm-time              | ✅ | ✅ | ☑ | ⚠ | ☑ | ☑ |
| tctl-temp               | ✅ | ✅ | ☑ | ✅ | ☑ | ☑ |
| vrm-current             | ✅ | ☑ | ☑ | ✅ | ☑ | ☑ |
| vrmsoc-current          | ✅ | ☑ | ☑ | ✅ | ☑ | ☑ |
| vrmmax-current          | ✅ | ☑ | ☑ | ✅ | ☑ | ☑ |
| vrmsocmax-current       | ✅ | ☑ | ☑ | ✅ | ☑ | ☑ |
| psi0-current            | ✅ | ☑ | ☑ | ⚠ | ☑ | ☑ |
| psi0soc-current         | ✅ | ☑ | ☑ | ⚠ | ☑ | ☑ |
| max-socclk-frequency    | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| min-socclk-frequency    | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| max-fclk-frequency      | ✅ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| min-fclk-frequency      | ✅ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| max-vcn                 | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| min-vcn                 | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| max-lclk                | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| min-lclk                | ☑ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| max-gfxclk              | ⚠ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| min-gfxclk              | ⚠ | ☑ | ☑ | ⛔ | ⛔ | ⛔ |
| prochot-deassertion-ramp| ☑ | ☑ | ☑ | ✅ | ☑ | ☑ |
| apu-skin-temp           | ⛔ | ⛔ | ⛔ | ✅ | ☑ | ☑ |
| dgpu-skin-temp          | ⛔ | ⛔ | ⛔ | ☑ | ☑ | ☑ |
| apu-slow-limit          | ⛔ | ⛔ | ⛔ | ⚠ | ☑ | ☑ |

# Processors of contributors
The following processors was used to create the support matrix
## [Raven Ridge](https://en.wikichip.org/wiki/amd/cores/raven_ridge) (Zen)
- R3 2300U
- R5 2500U
- R7 2700U
- Ryzen Embedded V1000
- 2400G
## [Picasso](https://en.wikichip.org/wiki/amd/cores/picasso) (Zen+)
## [Dali](https://en.wikichip.org/wiki/amd/cores/dali) (Zen)
## [Renoir](https://en.wikichip.org/wiki/amd/cores/renoir) (Zen 2)
- PRO 4750U
## [Lucienne](https://en.wikichip.org/wiki/amd/cores/lucienne) (Zen 2)
## [Cezanne](https://en.wikichip.org/wiki/amd/cores/cezanne) (Zen 3)

# Laptop/Motherboards
- HP db-series
- ThinkPad A485
- ThinkPad E485/E585
- ThinkPad T14s
