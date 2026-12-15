# Container Support Matrix

This file is the source of truth for `container matrix`. The command renders
the status portion as a compact terminal table, while this document retains the
full smoke commands, limitations, and evidence. The OS columns record shell
smoke support. The GUI column records whether a GUI command can initialize
through the dedicated `container gui` Xvnc image.

Status terms:

- `ok`: the smoke command starts far enough to validate runtime dependencies;
- `partial`: a documented launcher or subset works, but another common path
  still has a known limitation;
- `blocked`: the blocker is outside the runtime image, such as required site
  configuration, missing entitlement, or modulefile semantics for that OS;
- `not yet validated`: no maintained smoke result has been recorded yet;
- `n/a`: the tool has no meaningful GUI smoke in this matrix.

The OS columns use representative images for each family: CentOS 7 for EL7,
AlmaLinux 8 for EL8, AlmaLinux 9 for EL9, and AlmaLinux 10 for EL10. EL8/EL9
are the primary supported enterprise runtimes for the current installed tool
set. EL7 uses Environment Modules 5.3 in the maintained image so current
modulefiles load correctly, but many modern vendor binaries require newer
GLIBC or library ABI baselines than EL7 can safely provide. EL10 is usable for
most tools but still exposes some vendor-specific compatibility gaps.

| Vendor / Tool / Version | EL7 Shell | EL8 Shell | EL9 Shell | EL10 Shell | GUI |
| --- | --- | --- | --- | --- | --- |
| Ansys / LS-DYNA `R17.0.1 AVX2 Open MPI` | not yet validated | ok: all 8 variants, licensed 2-rank solve | ok: all 8 variants, licensed 2-rank solve | ok: all 8 variants, licensed 2-rank solve | n/a: CLI solver distributions |
| Ansys / LS-DYNA `R17.0.1 AVX-512 Intel MPI` | not yet validated | not yet validated: AVX-512 CPU required | not yet validated: AVX-512 CPU required | not yet validated: AVX-512 CPU required | n/a: CLI solver distributions |
| Ansys / LS-DYNA `R17.0.1 AVX-512 Open MPI` | not yet validated | partial: load and library resolution only; AVX-512 CPU required for solve | partial: load and library resolution only; AVX-512 CPU required for solve | partial: load and library resolution only; AVX-512 CPU required for solve | n/a: CLI solver distributions |
| Ansys / LS-DYNA `R17.0.1 single AVX2 Intel MPI + Open MPI` | not yet validated | ok: all 16 variants, licensed 2-rank solve | ok: all 16 variants, licensed 2-rank solve | ok: all 16 variants, licensed 2-rank solve | n/a: CLI solver distributions |
| Ansys / LS-DYNA `R17.0.1 single AVX-512 Intel MPI + Open MPI` | not yet validated | partial: load and library resolution only; AVX-512 CPU required for solve | partial: load and library resolution only; AVX-512 CPU required for solve | partial: load and library resolution only; AVX-512 CPU required for solve | n/a: CLI solver distributions |
| Ansys / Fluids `ansys/fluids/2026R1` | blocked: Fluent needs GLIBC 2.27 | ok: licensed Fluent and CFX solves, Fluent Meshing, 11 launchers | ok: licensed Fluent and CFX solves, Fluent Meshing, 11 launchers | ok: licensed Fluent and CFX solves, Fluent Meshing, 11 launchers | ok: EL9 Fluent, Workbench, CFX-Pre, CFD-Post, TurboGrid, EnSight, ICEM CFD, Forte, Chemkin, FENSAP-ICE, optiSLang |
| Synopsys / Design Compiler `syn/Y-2026.03-SP3` | blocked: requires GLIBC 2.18-2.28 | ok: version and licensed startup/exit | ok: version and licensed startup/exit | ok: version and licensed startup/exit | ok: Design Vision TopLevel window via EL9 runtime and `container gui` |
| Synopsys / Design Compiler `syn/Z-2026.12` | blocked: requires GLIBC 2.23+ | ok: version and licensed startup/exit | ok: version and licensed startup/exit | ok: version and licensed startup/exit | ok: Design Vision TopLevel window via EL9 runtime and `container gui` |
| Synopsys / TestMAX `testmax/Y-2026.03-SP3` | blocked: requires GLIBC 2.18-2.28 | ok: all version paths plus licensed `testmax_shell` startup/exit | ok: all version paths plus licensed `testmax_shell` startup/exit | ok: all version paths plus licensed `testmax_shell` startup/exit; legacy `tmax` uses child-scoped vendor FreeType compatibility | ok: TestMAX BlockWindow and shell console via EL9 runtime and `container gui` |
| Synopsys / TestMAX ALE `ale/Y-2026.03-SP3` | blocked: requires GLIBC 2.28 and ncurses 6 | ok: `ale_shell -version`, `ale_tran -help` | ok: `ale_shell -version`, `ale_tran -help` | ok: `ale_shell -version`, `ale_tran -help` | n/a |
| Synopsys / TestMAX ALE `ale/Z-2026.12` | blocked: requires GLIBC 2.28 | ok: `ale_shell -version`, `ale_tran -help` | ok: `ale_shell -version`, `ale_tran -help` | ok: `ale_shell -version`, `ale_tran -help` | n/a |
| Synopsys / DFTView `dftview/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `dftview -version` | ok: `dftview -version` | ok: `dftview -version` | ok: DFTView main window via EL9 runtime and `container gui` |
| Synopsys / DFTView `dftview/Z-2026.12` | not yet validated | blocked: bundled Qt6 needs `libgcc_s` GCC_12.0.0; the kit ships no `libgcc_s`; use `dftview/Y-2026.03-SP3` | blocked: same as EL8 | ok: `dftview -version` Z-2026.12 | not yet validated |
| Synopsys / VCAP `vcap/Y-2026.03-SP3` | blocked: requires GLIBC 2.25/2.27 | partial: `vcap -version` prints the correct release banner but returns 255 because arguments are interpreted as a command file | partial: correct Y-2026.03-SP3 release banner with the same nonzero command-file behavior | partial: correct Y-2026.03-SP3 release banner with the same nonzero command-file behavior | n/a |
| Synopsys / VCAP `vcap/Z-2026.12` | not yet validated | ok: `vcap -version` Z-2026.12 | ok: `vcap -version` Z-2026.12 | ok: `vcap -version` Z-2026.12 | n/a |
| Synopsys / VTRAN `vtran/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `vtran -version` | ok: `vtran -version` | ok: `vtran -version` | n/a: VUI is the installed graphical front end |
| Synopsys / Vtran `vtran/Z-2026.12` | not yet validated | ok: `vtran -version` Z-2026.12 | ok: `vtran -version` Z-2026.12 | ok: `vtran -version` Z-2026.12 | n/a |
| Synopsys / VUI `vui/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `vui -version` | ok: `vui -version` | ok: `vui -version` | ok: Initial Setup and Context-Sensitive Help windows via EL9 runtime and `container gui` |
| Synopsys / VUI `vui/Z-2026.12` | not yet validated | blocked: bundled Qt6 needs `libgcc_s` GCC_12.0.0; the kit ships no `libgcc_s`; use `vui/Y-2026.03-SP3` | blocked: same as EL8 | ok: `vui -version` Z-2026.12 | not yet validated |
| Synopsys / Yield Explorer `yieldexplorer/W-2025.06-SP2` | ok: startup reaches display initialization with locale warnings | ok: startup reaches display initialization | ok: startup reaches display initialization | ok: startup reaches display initialization | ok: W-2025.06-SP2 main window and offline default project via EL9 runtime and `container gui` |
| Synopsys / DSO.ai `dsoai/Y-2026.03-SP5` | not yet validated | ok: `dso_shell -help` reports SP5 | ok: `dso_shell -help` reports SP5 | ok: `dso_shell -help` reports SP5 | ok: `dso_shell -gui` opened the DelphiWww database/session window through EL9 Xvnc |
| Synopsys / DSO.ai `dsoai/Z-2026.12` | blocked: requires GLIBC 2.25 | ok: `dso_shell -help` reports Z-2026.12 | ok: `dso_shell -help` reports Z-2026.12 | ok: `dso_shell -help` reports Z-2026.12 | ok: `dso_shell -gui` opened the DelphiWww window through EL9 Xvnc |
| Synopsys / Avalon `avalon/X-2025.09-SP2` | not yet validated | ok: `licenseinfo -h` | ok: `licenseinfo -h` and Qt startup through `container gui` | not yet validated | partial: Avalon reached Qt initialization through the managed EL9 Xvnc display; no project was opened |
| Synopsys / Avalon `avalon/Z-2026.12` | blocked: `licenseinfo` needs libpng16 (EL7 ships libpng15) | ok: `licenseinfo -h` | ok: `licenseinfo -h` and Qt startup through `container gui` | ok: `licenseinfo -h` | partial: Avalon main process starts and its License Manager dialog renders through the managed EL9 Xvnc display; the site has no `avalon_key` feature |
| Synopsys / Core Tools `coretools/Y-2026.03-SP3` | blocked: GLIBC baseline not validated on EL7 | ok: `coreAssembler -help` | ok: `coreAssembler -help` | ok: `coreAssembler -help` | n/a: command-line core tool launcher |
| Synopsys / Core Tools `coretools/Z-2026.12` | blocked: requires ncurses 6 (`libtinfo.so.6`) | ok: `coreAssembler -version`, `coreBuilder -version` | blocked: bundled `libQt5Core.so.5` needs system ICU 60 (`libicui18n.so.60`, EL8 ABI); the kit bundles only ICU 50; use `coretools/Y-2026.03-SP3` | blocked: same ICU 60 requirement as EL9 | n/a: command-line core tool launcher |
| Synopsys / Custom Compiler `customcompiler/Y-2026.03-SP2` | not yet validated | not yet validated | ok: vendor GUI process remained running through `container gui` | not yet validated | ok: Custom Compiler GUI startup through the managed EL9 Xvnc display |
| Synopsys / Custom Compiler `customcompiler/Z-2026.12` | blocked: requires GLIBC 2.25 and libpng16 | ok: `cnversion` dependency check | ok: `cnversion` and Custom Compiler GUI startup through `container gui` | blocked: system `libfreetype.so.6` needs a newer HarfBuzz than the one the kit bundles (`hb_ot_tags_from_script_and_language`) | ok: Custom Compiler Z-2026.12 splash and startup-file sourcing through the managed EL9 Xvnc display |
| Synopsys / Custom Infrastructure `custominfrastructure/Y-2026.03-SP2` | not yet validated | not yet validated | ok: `cnversion -V` reports Y-2026.03-SP2 | not yet validated | n/a: shared custom-design runtime |
| Synopsys / Custom Infrastructure `custominfrastructure/Z-2026.12` | not yet validated | ok: `cnversion -V` reports Z-2026.12 | ok: `cnversion -V` reports Z-2026.12 | ok: `cnversion -V` reports Z-2026.12 | n/a: shared custom-design runtime |
| Synopsys / PrimeWave Reliability `primewavereliability/Y-2026.03-SP2` | not yet validated | not yet validated | ok: module loads matching Custom Compiler and `primewave_reliability -help` reaches the Custom Compiler command path | not yet validated | n/a: integrated Custom Compiler environment |
| Synopsys / PrimeWave Reliability `primewavereliability/Z-2026.12` | blocked: same as Custom Compiler Z-2026.12 | ok: loads with `customcompiler/Z-2026.12` | ok: loads with `customcompiler/Z-2026.12` | blocked: same as Custom Compiler Z-2026.12 | n/a: integrated Custom Compiler environment |
| Synopsys / Certitude `certitude/Y-2026.03-SP2` | not yet validated | partial: executable reaches Qt display initialization; headless `certitude -help` needs DISPLAY | ok: `certitude version`, executable startup, and `certitude_gui` through `container gui` | blocked: requires OpenSSL 1.1 compatibility ABI unavailable in the maintained EL10 image | ok: GUI process stayed running through the managed EL9 Xvnc display; no project or license checkout was requested |
| Synopsys / Certitude `certitude/Z-2026.12` | blocked: requires ncurses 6 (`libtinfo.so.6`) | ok: `certitude version` | ok: `certitude version` and `certitude_gui` through `container gui` | blocked: requires OpenSSL 1.1 compatibility ABI unavailable in the maintained EL10 image | ok: "Certitude (disconnected)" main window through the managed EL9 Xvnc display; no project or license checkout was requested |
| Synopsys / Embed-It! `embedit/Y-2026.09-SP1` | blocked: native library requires GLIBC 2.27 | ok: `integrator -help`, `integrator -version` | ok: `integrator -help`, `integrator -version`; developer-reported 512x64 register file generation with all views, including GDS and OASIS (needs the 64g `/dev/shm` default) | ok: `integrator -help`, `integrator -version` | partial: Agreement Confirmation rendered via EL9 runtime and `container gui`; legal acknowledgment was not accepted by the maintenance agent |
| Synopsys / Embed-It! `embedit/Z-2026.12` | blocked: native library requires GLIBC 2.25 | ok: `integrator -version` reports Z-2026.12 | ok: `integrator -version` reports Z-2026.12 | ok: `integrator -version` reports Z-2026.12 | not yet validated: the previous release reached the Agreement Confirmation dialog, which the maintenance agent does not accept |
| Synopsys / ESP `esp/Y-2026.03-SP3` | blocked: missing EL7 `libtinfo.so.6` ABI | ok: `esp_shell` startup/exit | ok: `esp_shell` startup/exit | ok: `esp_shell` startup/exit | n/a: the current binary rejects `-gui` and exposes no GUI command |
| Synopsys / ESP `esp/Z-2026.12` | not yet validated | ok: `esp_shell` startup/exit reports Z-2026.12 | ok: `esp_shell` startup/exit reports Z-2026.12 | ok: `esp_shell` startup/exit reports Z-2026.12 | n/a: no GUI command |
| Synopsys / Euclide `euclide/Z-2026.12` (Eclipse 4.34) | not yet validated | ok: `euclide -help` | ok: `euclide -help` and the workspace launcher through `container gui` | ok: `euclide -help` | ok: the Euclide workspace-selection launcher rendered through the managed EL9 Xvnc display |
| Synopsys / FineSim `finesim/Z-2026.12` | ok: `finesim -version` | ok: `finesim -version` | ok: `finesim -version` | ok: `finesim -version` | n/a: command-line simulator |
| Synopsys / LynxNXT `lynxnxt/Y-2026.03-SP5` | not yet validated | ok: `rtm_shell -help`, `tcl_shell` script | ok: `rtm_shell -help`, `tcl_shell` script | blocked: bundled `libharfbuzz.so.0` is older than EL10 system FreeType requires (`hb_ot_tags_from_script_and_language`) | partial: licensed `rtm_shell` startup loads the FPM template, then GUI initialization exits with `UI-74` (vendor packaging defect); use `lynxnxt/Y-2026.03-SP2` for the GUI |
| Synopsys / LynxNXT `lynxnxt/Z-2026.12` | not yet validated | ok: `rtm_shell -help`, `tcl_shell` script | ok: `rtm_shell -help`, `tcl_shell` script | blocked: bundled `libharfbuzz.so.0` is older than EL10 system FreeType requires (`hb_ot_tags_from_script_and_language`) | ok: licensed `rtm_shell -gui` in a copy of `fpm_FC_template` opens the LynxNXT Automation System window with `base_build` loaded; the SP5 `UI-74` defect is fixed (real bundled Python tree) |
| Synopsys / Photonic Solutions `photonicsolutions/Z-2026.12` | not yet validated | ok: `OptoDesigner -version` starts to the GTK display check | ok: `OptoDesigner -version` starts to the GTK display check | blocked: missing `libsecret-1.so.0` | ok: licensed `OptoDesigner` opens its main window and lists the SCL OptoD features; RSoft/OptSim are not part of this product from Z-2026.12 |
| Synopsys / QuantumATK `quantumatk/Z-2026.12` | not yet validated | ok: `atkpython -V` (Z-2026.12 build d60f8ca5c7a) and a script | ok: `atkpython -V` and a script | ok: `atkpython -V` and a script | ok: `quantumatk` opens the NanoLab main window with the example project (about 2 minutes to load add-ons) |
| Synopsys / Fusion Compiler `fusioncompiler/Y-2026.03-SP2` | blocked: requires GLIBC 2.18-2.28 and XCRYPT 2.0 | ok: `fc_shell -version` | ok: version plus licensed SAED14 `initial_map` of `DW_lzd`, forced `DW_div/cla`, and `DW_fp_add/mult/div/sqrt` with DWBB 202603.2, no `DWS-0401` | ok: `fc_shell -version` | ok: Fusion Compiler BlockWindow via EL9 runtime and `container gui` |
| Synopsys / Fusion Compiler `fusioncompiler/Y-2026.03-SP3` | blocked: requires GLIBC 2.22+ | ok: `fc_shell -version` | ok: `fc_shell -version` and the BlockWindow through `container gui` | ok: `fc_shell -version` | ok: Fusion Compiler BlockWindow (Design Planning) via EL9 runtime and `container gui` |
| Synopsys / VCS `vcs/Y-2026.03-SP1` | ok: `vcs -full64` | ok: `vcs -full64` | ok: `vcs -full64` | ok: `vcs -full64` | n/a |
| Synopsys / VCS `vcs/X-2025.06-SP2` with `vcs_gnu/9.2.0` | ok: licensed SystemVerilog + DPI-C compile/run with vcs_gnu X-2025.06 GCC 9.2.0 | ok: licensed SystemVerilog + DPI-C compile/run with vcs_gnu X-2025.06 GCC 9.2.0 | ok: licensed SystemVerilog + DPI-C compile/run with vcs_gnu X-2025.06 GCC 9.2.0; needs the image `bc`/`time` packages | partial: vcs_gnu binutils 2.33.1 cannot link EL10 `libnuma.so.1` (`.relr.dyn`); system GCC 14 or `vcs_gnu/13.3.0` passes | n/a |
| Synopsys / VCS `vcs/Z-2026.12` (with `vcs_docs`) and `vcs_gnu/13.3.0` from `vcs_gnu/Z-2026.12` | blocked: `vcs_gnu` binutils needs GLIBC 2.27 | ok: licensed SystemVerilog DPI-C compile/run with `vcs_gnu/13.3.0` | ok: licensed SystemVerilog DPI-C compile/run with `vcs_gnu/13.3.0` | ok: licensed SystemVerilog DPI-C compile/run with `vcs_gnu/13.3.0` (binutils 2.41) | not yet validated |
| Synopsys / Low Power Verification Tools `mvtools/K-2015.09-SP1` | blocked: inherited `C.UTF-8` locale aborts old binary | ok: `mvcmp -help` | ok: `mvcmp -help` | ok: `mvcmp -help` | n/a |
| Synopsys / DesignWare Memory Models `dmm/2002.12` | ok: `sl_admin -help` with locale warnings | ok: `sl_admin -help` | ok: `sl_admin -help` | blocked: missing old 32-bit runtime | n/a |
| Synopsys / SmartModel Library and DW VIP `dw_vip_sm/2009.06` | ok: `swiftcheck -u`, `sl_admin -help` with locale warnings | ok: `swiftcheck -u`, `sl_admin -help` | ok: `swiftcheck -u`, `sl_admin -help` | partially ok: `swiftcheck -u`; `sl_admin` blocked by missing `libpng12.so.0` | GUI not yet validated |
| Synopsys / VC SoC VIP Library `vc-vip-soc/Z-2026.12` | not yet validated | ok: `dw_vip_setup -help` | ok: `dw_vip_setup -help` | ok: `dw_vip_setup -help` | n/a: VIP model repository |
| Synopsys / VC Formal `vc_formal/Z-2026.12` | blocked: needs `libpng16.so.16` | ok: `vcf -help`, licensed `vcf -no_ui` startup (`fml_elite` checkout)/exit | ok: `vcf -help`, licensed `vcf -no_ui` startup/exit | ok: `vcf -help`, licensed `vcf -no_ui` startup/exit | not yet validated |
| Synopsys / VC Static `vc_static/Z-2026.12` (with `impl`) | blocked: needs GLIBC 2.18-2.27 | ok: `vc_static_shell -help` and batch startup/quit | ok: `vc_static_shell -help` and batch startup/quit | ok: `vc_static_shell -help` and batch startup/quit | not yet validated |
| Synopsys / Custom WaveView `wv/Z-2026.12` | blocked: needs OpenSSL 1.1 | ok: `wv -version` Z-2026.12 | ok: `wv -version` Z-2026.12 and the main window through `container gui` | blocked: requires OpenSSL 1.1 compatibility ABI unavailable in the maintained EL10 image | ok: WaveView Z-2026.12 main window via EL9 runtime and `container gui` |
| Synopsys / Laker ADP `laker_adp/2015.03` | ok: starts to DISPLAY check | ok: starts to DISPLAY check | ok: starts to DISPLAY check | blocked: missing `libpng12.so.0` | GUI not yet validated |
| Synopsys / Laker `laker/L-2026.12` | not yet validated | ok: `laker -h`, `streamOut -h` | ok: `laker -h`, `streamOut -h` | blocked: missing `libpng12.so.0` (and `libpng15.so.15` for `streamOut`) | ok: licensed `laker` opens the Laker L3 Plus [OpenAccess] home window (feature `Laker_Apex/L3_Plus` checked out) |
| Synopsys / Laker TCD `lakertcd/L-2026.12` | not yet validated | ok: `laker -h`; `T1` on PATH | ok: `laker -h`; `T1` on PATH | blocked: missing `libpng12.so.0` | ok: licensed `laker` opens the Laker L3 Plus [OpenAccess] window (`Laker_Apex/L3_Plus` checked out) |
| Synopsys / SiliconSmart `siliconsmart/V-2023.12-SP5` | ok: `siliconsmart -v` with locale warnings | ok: `siliconsmart -v` | ok: `siliconsmart -v` | blocked: missing `libpng12.so.0` | ok: `siliconsmart -help` via EL9 runtime and `container gui` |
| Synopsys / Verdi `verdi/Y-2026.03-SP1` | blocked: GLIBC > EL7 | ok: `verdi -id` plus supplementary link | ok: `verdi -id` plus supplementary link | ok: `verdi -id` plus supplementary link | ok: `verdi` via EL9 runtime and `container gui` |
| Synopsys / Verdi `verdi/Z-2026.12` (sibling `verdi_supp/Z-2026.12`) | blocked: needs `libpng16.so.16` | ok: `verdi -id` Z-2026.12 | ok: `verdi -id` Z-2026.12 and nTrace main window through `container gui` | ok: `verdi -id` Z-2026.12 | ok: Verdi nTrace main window via EL9 runtime and `container gui` |
| Synopsys / Verdi VMS `verdi_vms/Z-2026.12` (with `verdi_web`) | not yet validated | partial: `vms`/`eman` start and print usage; no site MySQL/VMS server is configured | partial: `vms`/`eman` start and print usage; no site MySQL/VMS server is configured | blocked: EMAN reports AlmaLinux 10 is unsupported | not yet validated |
| Synopsys / VC Replay `vc_replay/Z-2026.12` (base Verdi Z-2026.12, replay VCS Z-2026.12) | not yet validated | ok: `vc_replay -help` | ok: `vc_replay -help` | ok: `vc_replay -help` | n/a |
| Synopsys / Formality `fm/Y-2026.03-SP3` | blocked: requires GLIBC 2.25-2.28 | ok: `fm_shell -version` and shell startup/exit | ok: `fm_shell -version` and shell startup/exit | ok: `fm_shell -version` and shell startup/exit | ok: Formality main window via EL9 `fm_shell -gui` and `container gui` |
| Synopsys / IC Validator `icvalidator/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: complete `icv -V` subengine probe | ok: complete `icv -V` subengine probe | ok: complete `icv -V` subengine probe | ok: VUE Load Results window via EL9 `icv_vue` and `container gui` |
| Synopsys / IC Validator `icvalidator/Z-2026.12` | not yet validated | ok: `icv -version` Z-2026.12 | ok: `icv -V` subengine probe (8 Z-2026.12 lines) | ok: `icv -version` Z-2026.12 | ok: VUE window via EL9 `icv_vue` and `container gui` |
| Synopsys / Milkyway `mw/Z-2026.12` | not yet validated | ok: `Milkyway -version` Z-2026.12 | ok: `Milkyway -version` Z-2026.12 | ok: `Milkyway -version` Z-2026.12 | not yet validated |
| Synopsys / NanoTime `nt/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `nt_shell -version` and licensed startup/exit | ok: `nt_shell -version` and licensed startup/exit | ok: `nt_shell -version` and licensed startup/exit | blocked: standalone `nt_shell -gui` requires an unavailable `amsenv`; official Custom Compiler integration is enabled |
| Synopsys / NanoTime `nt/Z-2026.12` | blocked: no EL7 `libncurses.so.6` ABI | ok: `nt_shell -version` Z-2026.12 | ok: `nt_shell -version` Z-2026.12 | ok: `nt_shell -version` Z-2026.12 | blocked: standalone `nt_shell -gui` requires an unavailable `amsenv`; official Custom Compiler integration is enabled |
| Synopsys / Sentaurus PCM Studio `pcm_studio/Z-2026.12` | not yet validated | blocked: `pcmstudio` needs `libtbbmalloc.so.2`; the kit bundles only `libtbb.so.12` | blocked: same | blocked: same | blocked: same |
| Synopsys / PrimePower RTL `pprtl/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `pprtl -version` and licensed startup/exit | ok: `pprtl -version` and licensed startup/exit | ok: `pprtl -version` and licensed startup/exit with EL10-scoped vendor FreeType compatibility path | n/a |
| Synopsys / PrimePower RTL `pprtl/Z-2026.12` | blocked: no EL7 `libncurses.so.6` ABI | ok: `pprtl -version` and licensed startup/exit | ok: `pprtl -version` and licensed startup/exit | ok: `pprtl -version` and licensed startup/exit, no FreeType workaround needed | n/a |
| Synopsys / IC Compiler II `icc2/Y-2026.03-SP2` | blocked: requires GLIBC 2.18-2.28 and XCRYPT 2.0 | ok: `icc2_shell -version` | ok: version and licensed startup/exit | ok: `icc2_shell -version` | ok: IC Compiler II BlockWindow via EL9 runtime and `container gui` |
| Synopsys / IC Compiler II `icc2/Y-2026.03-SP3` | blocked: requires GLIBC 2.22+ | ok: `icc2_shell -version` | ok: `icc2_shell -version` and the BlockWindow through `container gui` | ok: `icc2_shell -version` | ok: IC Compiler II BlockWindow via EL9 runtime and `container gui` |
| Synopsys / IC Validator WorkBench `icv_workbench/Z-2026.12` (with `icv_workbench_python`) | blocked: bundled Python 3.11 needs GLIBC 2.26/2.27 | ok: `icvwb -help`, bundled Python 3.11.8 | ok: `icvwb -help` and the main window through `container gui` | ok: `icvwb -help`, bundled Python 3.11.8 | ok: Synopsys IC Validator WorkBench main window via EL9 runtime and `container gui` |
| Synopsys / IC Compiler `icc/Z-2026.12` | blocked: needs Qt4 `libQtScript.so.4`, which the kit does not bundle (RPATH points at vendor build paths) | blocked: same Qt4 gap | blocked: same Qt4 gap | blocked: same Qt4 gap | blocked: same Qt4 gap; Y-2026.03 has the same gap |
| Synopsys / Library Compiler `lc/Y-2026.03-SP3` | blocked: requires GLIBC 2.18 and 2.25-2.28 | ok: version and licensed startup/exit | ok: version and licensed startup/exit | ok: version and licensed startup/exit | n/a: `lc_shell` exposes no GUI option |
| Synopsys / RTL Architect `rtla/Y-2026.03-SP2` | blocked: requires GLIBC 2.18/2.22/2.25/2.27/2.28 and XCRYPT 2.0 | ok: `rtl_shell -version` and `lm_shell -version` | ok: versions plus licensed RTL Architect and Library Manager startup/exit | ok: `rtl_shell -version` and `lm_shell -version` | ok: RTL Architect BlockWindow via EL9 runtime and `container gui` |
| Synopsys / RTL Architect `rtla/Y-2026.03-SP3` | not yet validated | ok: `rtl_shell -version`, `lm_shell -version` | ok: `rtl_shell -version`, `lm_shell -version`, BlockWindow through `container gui` | ok: `rtl_shell -version`, `lm_shell -version` | ok: RTL Architect BlockWindow via EL9 runtime and `container gui` |
| Synopsys / Prime `prime/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: version checks plus licensed PrimeTime and PrimePower startup/exit | ok: version checks plus licensed PrimeTime and PrimePower startup/exit | ok: version checks plus licensed PrimeTime and PrimePower startup/exit | ok: PrimeTime main window via EL9 `pt_shell -gui` and `container gui` |
| Synopsys / Prime `prime/Z-2026.12` (with `prime_python`) | blocked: no EL7 `libtinfo.so.6` ABI | ok: version checks plus licensed PrimeTime startup/exit, `primepower -version` | ok: version checks plus licensed PrimeTime startup/exit, `primepower -version` | blocked: system `libfreetype.so.6` needs a newer HarfBuzz than the bundled one (`hb_ot_tags_from_script_and_language`); use `prime/Y-2026.03-SP3` | ok: PrimeTime main window via EL9 `pt_shell -gui` and `container gui` |
| Synopsys / PrimeLib `primelib/Y-2026.03-SP3` | blocked: requires GLIBC 2.18 and 2.25-2.28 plus newer zlib ABI | ok: licensed `primelib -version` | ok: licensed `primelib -version` | ok: licensed `primelib -version` | n/a: the installed command is a Tcl shell and exposes no GUI option |
| Synopsys / PrimeLib `primelib/Z-2026.12` | not yet validated | ok: licensed `primelib -version` Z-2026.12 | ok: licensed `primelib -version` Z-2026.12 | ok: licensed `primelib -version` Z-2026.12 | n/a: Tcl shell |
| Synopsys / PrimeSim `primesim/Z-2026.12` | blocked: vendor requires GLIBC 2.28+ | ok: `primesim -version` (PrimeSim Pro Z-2026.12) | ok: `primesim -version` (PrimeSim Pro Z-2026.12) | ok: `primesim -version` (PrimeSim Pro Z-2026.12) | n/a |
| Synopsys / PrimeSim XA `xa/Z-2026.12` | blocked: vendor requires GLIBC 2.28+ | ok: `xa -version` Z-2026.12 | ok: `xa -version` Z-2026.12 | ok: `xa -version` Z-2026.12 | n/a |
| Synopsys / PrimeSim RA bundle `cck`, `cf`, `primesim_di`, `primesim_dr`, `primesim_emir` `/Z-2026.12` | not yet validated | ok: help/version of all five report Z-2026.12 | ok: help/version of all five report Z-2026.12 | partial: `primesim_di`, `primesim_dr`, `primesim_emir` ok; `cck` and `customfault` hit the system FreeType/HarfBuzz mismatch | n/a |
| Synopsys / PrimeSim HT `primesim_ht/Z-2026.12` | not yet validated | ok: `primesim_ht -help` Z-2026.12 | ok: `primesim_ht -help` Z-2026.12 | ok: `primesim_ht -help` Z-2026.12 | n/a |
| Synopsys / QuickCap `quickcap/Y-2026.03-SP3` | blocked: missing `libtirpc.so.3` | ok: `quickcap`/`qtfx` usage and `qtfx -licenses` | ok: `quickcap`/`qtfx` usage and `qtfx -licenses` | ok: `quickcap`/`qtfx` usage and `qtfx -licenses` | n/a: `-x` visualization requires an input model and no standalone GUI or bundled smoke model is provided |
| Synopsys / QuickCap `quickcap/Z-2026.12` | blocked: missing `libtirpc.so.3` | ok: `quickcap -version` Z-2026.12 | ok: `quickcap -version` Z-2026.12 and `qtfx -licenses` | ok: `quickcap -version` Z-2026.12 | n/a |
| Synopsys / Raphael FX `raphael_fx/Z-2026.12` | ok: `raphael_fx -h` usage | ok: `raphael_fx -h` usage | ok: `raphael_fx -h` usage | ok: `raphael_fx -h` usage | not yet validated |
| Synopsys / Common Licensing `scl/2026.12` | blocked: `lmgrd` needs GLIBC 2.28 | ok: `lmutil` 11.19.10.0, `lmgrd` 11.19.10.2 | ok: `lmutil` 11.19.10.0, `lmgrd` 11.19.10.2 | ok: `lmutil` 11.19.10.0, `lmgrd` 11.19.10.2 | n/a |
| Synopsys / TCAD Sentaurus `sentaurus/Z-2026.12` | not yet validated | ok: `sdevice -v` Z-2026.12 | ok: `sdevice -v` Z-2026.12 and Sentaurus Workbench through `container gui` | ok: `sdevice -v` Z-2026.12 | ok: SWB vZ-2026.12 main window via EL9 runtime and `container gui` (needs `STDB` set to a project directory) |
| Synopsys / Silicon WorkBench `siwb_workbench/Z-2026.12` | not yet validated | ok: `siwb -help` Z-2026.12 | ok: `siwb -help` Z-2026.12 and main window through `container gui` | ok: `siwb -help` Z-2026.12 | ok: Synopsys Silicon WorkBench main window via EL9 runtime and `container gui` |
| Synopsys / S-Litho `slitho/Z-2026.12` | not yet validated | ok: `slitho -version` Z-2026.12 | ok: `slitho -version` Z-2026.12 | ok: `slitho -version` Z-2026.12 | not yet validated |
| Synopsys / S-Metro `smetro/Z-2026.12` | not yet validated | ok: `pwa -version` Z-2026.12, `pwa_python3` | ok: `pwa -version` Z-2026.12, `pwa_python3` | ok: `pwa -version` Z-2026.12, `pwa_python3` | not yet validated |
| Synopsys / Sentaurus Process Explorer `spx/Z-2026.12` | not yet validated | ok: `spx --version` Z-2026.12, `spx-server-admin --help` | ok: `spx --version` Z-2026.12, `spx-server-admin --help` | blocked: requires OpenSSL 1.1 compatibility ABI unavailable in the maintained EL10 image | not yet validated |
| Synopsys / SpyGlass `spyglass/Z-2026.12` (with `ufe_optional_spyglass-vcs`) | ok: `sg_shell -help` usage | ok: `spyglass -version`, `spyglass_lc -version`, `sg_shell -help` | ok: `spyglass -version` exit 0, `spyglass_lc -version` Z-2026.12, UFE home resolves | ok: `spyglass -version`, `sg_shell -help` | not yet validated |
| Synopsys / StarRC `starrc/Y-2026.03-SP3` | blocked: no EL7 `libncurses.so.6` ABI | ok: `StarXtract -v` and `starrc_shell` startup/exit | ok: `StarXtract -v` and `starrc_shell` startup/exit | ok: `StarXtract -v` and `starrc_shell` startup/exit | ok: StarRC LayoutWindow via EL9 `starrc_shell` `gui_start` and `container gui` |
| Synopsys / StarRC `starrc/Z-2026.12` | blocked: no EL7 `libncurses.so.6` ABI | ok: `StarXtract -v` and `starrc_shell` startup/exit (Z-2026.12) | ok: `StarXtract -v` and `starrc_shell` startup/exit (Z-2026.12) | ok: `StarXtract -v` and `starrc_shell` startup/exit (Z-2026.12) | n/a |
| Synopsys / ProGen `progen/V-2023.12-2` | ok: `progen -help` with locale warnings | ok: `progen -help` | ok: `progen -help` | ok: `progen -help` | n/a |
| Synopsys / Proteus LX `proteus_lx/V-2023.12-2` | ok: `proteus -version` with locale warnings | ok: `proteus -version` | ok: `proteus -version` | ok: `proteus -version` | n/a |
| Synopsys / Proteus WorkBench LX `proteus_wb_lx/V-2023.12-2` | ok: `pwbRecipeRun` reaches usage with locale warnings | ok: `pwbRecipeRun` reaches usage | ok: `pwbRecipeRun` reaches usage | ok: `pwbRecipeRun` reaches usage | blocked: `fwDebugger` reaches server-port connection handling via EL9 runtime and `container gui`, but full validation needs a real PWB server endpoint |
| Synopsys / HSPICE `hspice/Y-2026.03-SP1` | blocked: vendor requires GLIBC 2.28+ | ok | ok | ok | n/a |
| Synopsys / HSPICE `hspice/Z-2026.12` | blocked: vendor requires GLIBC 2.28+ | ok: licensed RC transient "job concluded" | ok: licensed RC transient "job concluded" | ok: licensed RC transient "job concluded" | n/a |
| Synopsys / FPGA Synplify Pro `fpga/Y-2026.03-SP1` | blocked: GLIBC > EL7 | ok | ok | ok | ok: `synplify_pro` via EL9 runtime and `container gui` |
| Synopsys / FPGA Synplify `fpga/Y-2026.09-SP1` | blocked: GLIBC 2.18/2.25 | ok: `synplify_base -version`, `synplify_elite -version` | ok: `synplify_base -version`, `synplify_elite -version` | ok: `synplify_base -version`, `synplify_elite -version` | ok: Synplify main window and the Synopsys License Agreement dialog via EL9 runtime and `container gui`; the agreement was not accepted |
| Cadence / Virtuoso IC `IC/251` Hotfix 25.10.090 | blocked: no EL7 `libmvec.so.1` ABI | ok: `virtuoso -W` reports IC25.1-64b.ISR9.35, OA 22.62.028 | ok: `virtuoso -W` reports IC25.1-64b.ISR9.35, OA 22.62.028 | ok: `virtuoso -W` reports IC25.1-64b.ISR9.35, OA 22.62.028 | ok: Virtuoso Studio IC25.1 ISR9.35 splash, CIW, and Dashboard via EL9 runtime and `container gui` |
| Cadence / Virtuoso IC `IC/261` Base 26.10.000 | blocked: no EL7 `libmvec.so.1` ABI | ok: `virtuoso -W` reports IC26.1-64b.42, OA 22.63.002 | ok: `virtuoso -W` reports IC26.1-64b.42, OA 22.63.002 | ok: `virtuoso -W` reports IC26.1-64b.42, OA 22.63.002 | ok: Virtuoso AI Studio IC26.1 CIW and Dashboard via EL9 runtime and `container gui` |
| Cadence / Xcelium `XCELIUM/2603` | blocked: GLIBC > EL7 | ok: `xrun` 26.03-s007 licensed SV compile/run | ok: `xrun` 26.03-s007 licensed SV compile/run | ok: `xrun` 26.03-s007 licensed SV compile/run | ok: `simvision` 26.03-s007 Waveform via EL9 runtime and `container gui` |
| Cadence / Xcelium `XCELIUM/2609` Hotfix 26.09.002 | blocked: `xrun` needs GLIBC 2.25/2.27/2.28 | ok: `xrun` 26.09-s002 licensed SV compile/run | ok: `xrun` 26.09-s002 licensed SV compile/run | ok: `xrun` 26.09-s002 licensed SV compile/run | ok: `simvision` 26.09 Waveform via EL9 runtime and `container gui` |
| Cadence / Xcelium `XCELIUM/26.09-s003` Hotfix 26.09.003 (default) | blocked: `xrun` needs GLIBC 2.25/2.27/2.28 | ok: `xrun` 26.09-s003 licensed SV and VHDL (`ieee`) compile/run | ok: `xrun` 26.09-s003 licensed SV and VHDL compile/run | ok: `xrun` 26.09-s003 licensed SV and VHDL compile/run | ok: `simvision` 26.09 Waveform via EL9 runtime and `container gui` |
| Cadence / Protium X3 PTM `PTM/26.02.630.s000` (default; `PTM/2602` is the same install via the `PTM2602` link) | blocked: Oracle/CentOS require newer GLIBC and library ABIs | ok: vendor `xeWrapper` launchers after `ptm_postdist`; Alma/Rocky `xeCompile`/`ptmRun` 26.02.630 with `proclim.sh` stack/data unlimited and DBIN/DBOUT set (Rocky 8 vendor-listed; Alma uses `NO_PLATFORM_REL_CHECK`); `ProtiumX3_Implementation_Debug` checkout; `sqlite3` present for SA/IXCOM `smnet.db` import; `ProtiumProfiler.sh -h` via the site launcher (PTM `libffi.so.7` child-scoped); `genWave -version` V317_2025-11 via the image's unversioned `python` (Python 3.6) | ok: same vendor-launcher checks on Alma/Rocky 9 (`NO_PLATFORM_REL_CHECK`) and license checkout; `sqlite3` present for SA/IXCOM `smnet.db` import; `ProtiumProfiler.sh -h` via the site launcher (PTM `libffi.so.7` child-scoped); `genWave -version` (Python 3.9) | ok: same vendor-launcher checks on Alma/Rocky 10 (`NO_PLATFORM_REL_CHECK`) and license checkout; `sqlite3` present for SA/IXCOM `smnet.db` import; `ProtiumProfiler.sh -h` via the site launcher (PTM `libffi.so.7` child-scoped); `genWave -version` (Python 3.12) | not yet validated: hardware/debug GUI needs a real Protium X3 target |
| Cadence / Protium X3 PTM `PTM/26.02.657.s002` (26.02.002 ISR2) | not yet validated | ok: vendor `xeWrapper` launchers after `ptm_postdist`; `xeCompile -version` V26.02.657.s002; `genWave -version` V333-4_2026-10; `ptmRun`, `ptmconfig`, `ProtiumProfiler.sh` on PATH; conflicts with other `cadence/PTM` versions | ok: same launcher and version checks on Alma 9 | not yet validated | not yet validated: hardware/debug GUI needs a real Protium X3 target |
| Cadence / IXCOM and HDLICE `IXCOM/2607` | blocked: IXCOM requires newer GLIBC and HDLICE requires `libtirpc.so.3` | ok: Alma/Rocky `ixcom`, `hdlice`, `hdlice_nse` 26.07.607 via vendor `xeWrapper` after `ixcom_postdist` | ok: Alma/Rocky `ixcom`, `hdlice`, `hdlice_nse` 26.07.607 via vendor `xeWrapper` | ok: Alma/Rocky `ixcom`, `hdlice`, `hdlice_nse` 26.07.607 via vendor `xeWrapper` | n/a: command-line integration tools |
| Cadence / SPB Allegro and OrCAD `SPB/251` Hotfix 25.10.060 | not yet validated | ok: `allegro_batch`/`allegro_uprev -version` report 25.1-S060 | ok: `allegro_batch`/`allegro_uprev -version` report 25.1-S060 | blocked: EL10 lacks `libtiff.so.5` ABI | ok: Allegro 25.1 Product Choices dialog via EL9 runtime and `container gui` |
| Cadence / SPB Allegro and OrCAD `SPB/261` Base 26.10.000 | blocked: `allegro_batch` needs `libtirpc.so.3` (EL7 ships `.so.1`) | ok: `allegro_batch`/`allegro_uprev -version` report 26.1-P001 | ok: `allegro_batch`/`allegro_uprev -version` report 26.1-P001 | ok: `allegro_batch`/`allegro_uprev -version` report 26.1-P001 | ok: Allegro X Designer 26.1-2026-P001 PCB editor via EL9 runtime and `container gui`, licensed checkout/return seen in OML |
| Cadence / Sigrity and Celsius `SIGRITY/20251` Hotfix 25.10.400 | not yet validated | ok: command paths and 25.1.4 build manifest | ok: command paths and 25.1.4 build manifest | not yet validated | ok: licensed PowerSI II Layout Workbench 400 via EL9 runtime and `container gui` |
| Cadence / Sigrity and Celsius `SIGRITY/20261` Base 26.10.000 (also `CELSIUS/261`) | blocked: binaries need GLIBC 2.18-2.28 | ok: command paths and 26.1.0.09161.689512 build manifest | ok: command paths and 26.1.0.09161.689512 build manifest | ok: command paths and build manifest; `powersi` GUI reaches Choose License Suites (EL10 image now ships `gtk3`) | ok: licensed PowerSI II Layout Workbench 26.1.0.09161.689512 via EL9 runtime and `container gui` |
| Cadence / AWR Design Environment (Virtuoso Studio RF) `AWR/261` Base 26.10.000 | blocked: bundled libstdc++ needs GLIBC 2.18/2.25 | ok: licensed headless `awrde_hl` on the `10GHz_LNA` example (MWO_228 out/in) | ok: licensed headless `awrde_hl` on the `10GHz_LNA` example (MWO_228 out/in) | ok: licensed headless `awrde_hl` on the `10GHz_LNA` example (MWO_228 out/in) | ok: `vsrf` via EL9 runtime and `container gui` checked out MWO_228/VSS_350 and reached the per-user first-run terms dialog |
| Cadence / Helium `HELIUM/2602` | not yet validated | not yet validated | ok: `helium -version` reports 26.02-s001 | not yet validated | ok: Helium Launcher via EL9 runtime and `container gui`; screenshot captured through the local maintenance venv |
| Cadence / Incisive `INCISIVE/152` | ok: `irun`/`ncsim` with locale warnings | ok: `irun`/`ncsim` | ok: `irun`/`ncsim` | blocked: missing old 32-bit runtime | ok: `simvision` via EL9 runtime and `container gui`; CUA screenshot captured through the local maintenance venv |
| Cadence / Liberate Characterization Portfolio `LIBERATE/261` Hotfix 26.11.206-HF3 | blocked: missing `libreadline.so.7` | ok: `liberate -version` reports 26.1.1.206; Tcl session needs unlicensed `Liberate_Server` | ok: `liberate -version` reports 26.1.1.206; Tcl session needs unlicensed `Liberate_Server` | ok: `liberate -version` reports 26.1.1.206; Tcl session needs unlicensed `Liberate_Server` | n/a: the installed launcher exposes Tcl/Python command modes and no standalone GUI option |
| Cadence / Stratus `STRATUS/2601` | blocked: GLIBC > EL7 | ok: 26.01-s005; module load/unload, Tcl/SSH safety | ok: 26.01-s005; module load/unload, Tcl/SSH safety | ok: 26.01-s005; module load/unload, Tcl/SSH safety | ok: 26.01-s005 `stratus_ide` welcome screen via EL9 runtime and `container gui` |
| Cadence / Digital Design Implementation `DDI/261` ISR1 26.11 | blocked: no EL7 `libmvec.so.1` | ok: Genus 26.11-s093_1, Innovus v26.11-s137_1, Joules Signoff v26.11-s016_1 | ok: Genus, Innovus, Joules Signoff 26.11 | partial: Genus and Innovus 26.11 ok; Joules Signoff blocked (no EL10 package provides `libtatlas.so.3`) | ok: Innovus 26.11 main window via EL8 runtime and `container gui`; EL9 GUI segfaults |
| Cadence / Cerebrus AI optimization `CEREBRUS/261` ISR2 26.12 + `DDI/261` | not yet validated | ok: `cerebrus -version` CBRS26.12-s001_1 after the clean ISR2 reinstall | ok: `cerebrus -version` CBRS26.12-s001_1; official `outer_control_flow` RAK previously completed on ISR1 CBRS26.11-s002_1; Cerebrus payload byte-identical to the validated ISR2 tree | ok: `cerebrus -version` CBRS26.12-s001_1 | n/a: coordinated batch flow |
| Cadence / Midas safety verification `MIDAS/2603` | not yet validated | not yet validated | ok: GUI shell reports Midas USF 26.03.002 | not yet validated | ok: `midas` via EL9 runtime and `container gui` |
| Cadence / EMX `EMX/20261` Hotfix 26.11.000-ISR1 | not yet validated | ok: `emx --version` EMX 2026.1.1 | ok: `emx --version` EMX 2026.1.1 | ok: `emx --version` EMX 2026.1.1 | ok: bundled ParaView 5.13.1 via EL9 runtime and `container gui` (payload unchanged by ISR1) |
| Cadence / Spectre `SPECTRE/251` Hotfix 10.14.493 | blocked: no EL7 `libmvec.so.1` | ok: `spectre -W` reports 25.1.0.493.isr14; licensed RC transient 0 errors | ok: `spectre -W` reports 25.1.0.493.isr14; licensed RC transient 0 errors | ok: `spectre -W` reports 25.1.0.493.isr14; licensed RC transient 0 errors | n/a |
| Cadence / Spectre `SPECTRE/261` Hotfix 10.01.555 (CDSHOME IC261) | blocked: no EL7 `libmvec.so.1` | ok: `spectre -W` reports 26.1.0.555.isr1; licensed RC DC 0 errors | ok: `spectre -W` reports 26.1.0.555.isr1; licensed RC DC 0 errors | ok: `spectre -W` reports 26.1.0.555.isr1; licensed RC DC 0 errors | n/a |
| Cadence / Spectre `SPECTRE/26.1.0.580.isr2` Hotfix 10.02.580 (default; CDSHOME IC261) | blocked: no EL7 `libmvec.so.1` | ok: `spectre -W` reports 26.1.0.580.isr2; licensed RC transient 0 errors | ok: `spectre -W` reports 26.1.0.580.isr2; licensed RC transient 0 errors | ok: `spectre -W` reports 26.1.0.580.isr2; licensed RC transient 0 errors | n/a |
| Cadence / Conformal `CONFRML/261` Hotfix 26.10.300 | blocked: GLIBC 2.25/2.28 > EL7 | ok: `lec` 26.10-s300; licensed LEC adder compare 5/5 equivalent | ok: `lec` 26.10-s300; licensed LEC adder compare 5/5 equivalent | ok: `lec` 26.10-s300; licensed LEC adder compare 5/5 equivalent | ok: `lec -gui -xl` main window via EL9 runtime and `container gui` |
| Cadence / Pegasus `PEGASUS/251` Hotfix 25.14.000-ISR4 | blocked: GLIBC > EL7 | ok: 25.14-s010; licensed DRC width check found the expected 1 violation | ok: 25.14-s010; licensed DRC width check found the expected 1 violation | ok: 25.14-s010; licensed DRC width check found the expected 1 violation | ok: `pegasusgui` 25.14 via EL9 runtime and `container gui` |
| Cadence / Pegasus `PEGASUS/261` Base 26.10.000 | blocked: GLIBC 2.28 > EL7 | ok: 26.10-p012; licensed DRC width check found the expected 1 violation | ok: 26.10-p012; licensed DRC width check found the expected 1 violation | ok: 26.10-p012; licensed DRC width check found the expected 1 violation | ok: `pegasusgui` 26.10 via EL9 runtime and `container gui` |
| Cadence / Pegasus DFM `PEGASUSDFM/261` Hotfix 26.11.000-ISR1 | blocked: LPA needs GLIBC 2.18/2.23 > EL7 | ok: `PEGASUSDFMVersion` 26.11.000, LPA/CMP 26.1.1-s049, `pegasus-cpa` help | ok: `PEGASUSDFMVersion` 26.11.000, LPA/CMP 26.1.1-s049, `pegasus-cpa` help | ok: `PEGASUSDFMVersion` 26.11.000, LPA/CMP 26.1.1-s049, `pegasus-cpa` help | blocked: documented Design Review needs the separately supplied `k2_viewer` and real design data |
| Cadence / Pegasus DFM `PEGASUSDFM/26.12.000` Hotfix 26.12.000-ISR2 (default) | blocked: LPA needs GLIBC 2.27 > EL7 | ok: `PEGASUSDFMVersion` 26.12.000, LPA 26.1.2-s046 | ok: `PEGASUSDFMVersion` 26.12.000, LPA 26.1.2-s046, `pegasus-cpa -help` | ok: `PEGASUSDFMVersion` 26.12.000, LPA 26.1.2-s046 | blocked: documented Design Review needs the separately supplied `k2_viewer` and real design data |
| Cadence / Modus `MODUS/251` | ok | ok | ok | ok | ok: `modus -gui` via EL8/EL9 runtime and `container gui` |
| Cadence / Modus `MODUS/261` Base 26.10.000 | ok: Modus 26.10-p003_1 `-version` | ok: Modus 26.10-p003_1 `-version` | ok: Modus 26.10-p003_1 `-version` | ok: Modus 26.10-p003_1 `-version` | ok: `modus -gui` main window via EL9 runtime and `container gui` |
| Cadence / Signoff Suite `SSV/261` ISR1 26.11 | blocked: no EL7 `libreadline.so.7` | ok: Tempus and Voltus v26.11-s138_1 | ok: Tempus and Voltus 26.11; Tempus batch shell | ok: Tempus and Voltus 26.11; Tempus batch shell | ok: Tempus 26.11 main window via EL8 runtime and `container gui`; EL9 GUI segfaults |
| Cadence / Verisium Debug AGL `VERISIUMDBGAGL8/2609` Update 26.10.081 | partial: `verisium_debug -version` 26.10.081-a; app not validated | ok: `verisium_debug -version` 26.10.081-a | ok: `verisium_debug -version` 26.10.081-a | ok: `verisium_debug -version` 26.10.081-a | ok: Verisium Debug welcome window via EL9 runtime and `container gui` with `cadence/XCELIUM/2609` loaded (needs `xrun` on PATH); licensed `verisium_debug` checkout/return seen in OML |
| Cadence / Verisium Debug AGL `VERISIUMDBGAGL8/26.12.081` Update 26.12.081 (default) | partial: `verisium_debug -version` 26.12.081-a; app not validated | ok: `verisium_debug -version` 26.12.081-a | ok: `verisium_debug -version` 26.12.081-a | ok: `verisium_debug -version` 26.12.081-a | ok: Verisium Debug welcome window via EL9 runtime and `container gui` with `cadence/XCELIUM/26.09-s003` loaded |
| Cadence / Verisium Manager AGL `VERISIUMMGRAGL/2603` | ok: 26.07-a020 | ok: 26.07-a020 | ok: 26.07-a020 | ok: 26.07-a020 | blocked: `vmanager` requires a server profile name or URL before GUI launch |
| Cadence / Verisium Manager AGL `VERISIUMMGRAGL/2609` Update 26.10.010 | ok: 26.10-a010 | ok: 26.10-a010 | ok: 26.10-a010 | ok: 26.10-a010 | blocked: `vmanager` requires a server profile name or URL before GUI launch |
| Cadence / Verisium Manager AGL `VERISIUMMGRAGL/26.11-a010` Update 26.11.010 (default) | ok: 26.11-a010 | ok: 26.11-a010 | ok: 26.11-a010 | ok: 26.11-a010 | blocked: `vmanager` requires a server profile name or URL before GUI launch |
| Intel Altera / Quartus Prime Pro `26.1` | ok | ok | ok | ok | ok: `quartus` via EL9 runtime and `container gui` |
| Intel / oneAPI Toolkit `intel/oneapi/2026.1` with oneDAL 2026.1 | blocked: compiler requires GLIBC 2.18/2.28 | ok: `icpx`+MKL, `ifx`, 2-rank MPI, and oneDAL sample | ok: `icpx`+MKL, `ifx`, 2-rank MPI, and oneDAL sample | ok: `icpx`+MKL, `ifx`, 2-rank MPI, and oneDAL sample | ok: VTune Profiler 2026.2 via EL9 runtime and `container gui`; oneDAL is a library |
| Intel / oneAPI Toolkit `intel/oneapi/2026.2` (with oneDAL 2026.2) | blocked: compiler requires GLIBC 2.18/2.28 | ok: `icpx`+MKL, `ifx`, 2-rank MPI with libfabric 2.6.13, oneDAL version sample, clean aggregate unload | ok: `icpx`+MKL, `ifx`, 2-rank MPI with libfabric 2.6.13, oneDAL version sample, clean aggregate unload | ok: `icpx`+MKL, `ifx`, 2-rank MPI with libfabric 2.6.13, oneDAL version sample, clean aggregate unload | ok: VTune Profiler 2026.6 Welcome window via EL9 runtime and `container gui` |
| Intel / Advisor `intel/advisor/2026.0` | ok: `advixe-cl --version` with locale warnings | ok: `advixe-cl --version` | ok: `advixe-cl --version` | ok: `advixe-cl --version` | ok: Advisor 2026.0 Welcome and Project Navigator via EL9 runtime and `container gui` |
| AMD Xilinx / Vivado `2026.1` | ok | ok | ok | ok | ok: `vivado` via EL9 runtime and `container gui` |
| AMD Xilinx / Vivado `2026.2` | blocked: Vivado/Vitis require GLIBC 2.18/2.25/2.27 | ok: Vivado batch and `-version`, Vitis, `v++`, `xsdb` | ok: Vivado batch and `-version`, Vitis, `v++`, `xsdb` | ok: Vivado batch and `-version`, Vitis, `v++`, `xsdb` | ok: `vivado` main window via EL9 runtime and `container gui` |
| AMD Xilinx / XRT development `2.20.197` via `amd/2025.2` | not yet validated | ok: C++ compile/link/run, Python import, offline xclbin write/read; developer-reported Vitis hardware emulation run passes (xsim needs the 64g `/dev/shm` default) | not yet validated | not yet validated | n/a |
| AMD Xilinx / XRT development `2.23.244` via `amd/2026.1` | not yet validated | ok: C++ compile/link/run, Python import, offline xclbin write/read | not yet validated | not yet validated | n/a |
| AMD Xilinx / XRT development `2.26.149` via `amd/2026.2` | blocked: system GCC lacks C++17; GLIBCXX 3.4.20 | ok: C++ compile/link/run, CMake discovery, Python import, offline xclbin write/read | blocked: EL8 build ABI (Python 3.6 `pyxrt`, Boost 1.66, OpenSSL 1.1); no `uuid/uuid.h` | blocked: EL8 build ABI (Python 3.6 `pyxrt`, OpenSSL 1.1); no `uuid/uuid.h` | n/a |
| Achronix / ACE `10.5.2` | ok | ok | ok | ok | ok: `ace` via EL9 runtime and `container gui` |
| Arm / Fast Models `ARM/FastModels/11.31` | blocked: EL7 system `libstdc++` lacks required GLIBCXX/CXXABI symbols | blocked: EL8 system `libstdc++` lacks `GLIBCXX_3.4.26` | ok: `simgen --version` | ok: `simgen --version` | not yet validated |
| Arm / Fast Models `ARM/FastModels/11.26` | blocked: EL7 system `libstdc++` lacks required GLIBCXX/CXXABI symbols | ok: `model_shell64 --version`, `simgen --version` | ok: `model_shell64 --version`, `simgen --version` | ok: `model_shell64 --version`, `simgen --version` | not yet validated |
| Open source / Open MPI `openmpi/5.0.11` | blocked: bundled libevent requires GLIBC 2.25+ | ok: 2-rank C MPI smoke | ok: 2-rank C MPI smoke | ok: 2-rank C MPI smoke | n/a |
| Open source / Open MPI `openmpi/4.0.5` | not yet validated | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | n/a |
| Open source / Open MPI `openmpi/4.0.7` | not yet validated | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | ok: C and Fortran mpi_f08 compile and 2-rank allreduce | n/a |
| Open source / Go `go/1.27.4` | ok: `go version` and Go hello-world compile/run | ok: `go version` and Go hello-world compile/run | ok: `go version` and Go hello-world compile/run | ok: `go version` and Go hello-world compile/run | n/a |
| Open source / Go `go/1.27.5` | not yet validated | ok: `go version` go1.27.5 | ok: `go version` go1.27.5 | ok: `go version` go1.27.5 | n/a |
| Open source / Node.js `nodejs/24.22.3` | blocked: official binary requires newer GLIBC/libstdc++ ABI than EL7 | ok: Node 24.22.3, npm 11.19.1, corepack 0.36.0, JavaScript smoke | ok: Node 24.22.3, npm 11.19.1, corepack 0.36.0, JavaScript smoke | ok: Node 24.22.3, npm 11.19.1, corepack 0.36.0, JavaScript smoke | n/a |
| Open source / Node.js `nodejs/24.24.0` | blocked: official binary requires newer GLIBC/libstdc++ ABI than EL7 | ok: Node 24.24.0 | ok: Node 24.24.0 | ok: Node 24.24.0 | n/a |
| Open source / Node.js LTS `nodejs/26.13.1` | blocked: official binary requires GLIBC 2.25+ | ok: Node 26.13.1, npm 11.20.0, JavaScript smoke | ok: Node 26.13.1, npm 11.20.0, JavaScript smoke | ok: Node 26.13.1, npm 11.20.0, JavaScript smoke | n/a |
| Open source / Node.js LTS `nodejs/26.15.0` | blocked: official binary requires GLIBC 2.25+ | ok: Node 26.15.0 | ok: Node 26.15.0 | ok: Node 26.15.0 | n/a |
| Benchmark / SPEC CPU2026 `SPEC/CPU2026/1.0.1` | blocked: bundled `specperl` requires newer GLIBC/libxcrypt ABI than EL7 | ok: `runcpu --version` | ok: `runcpu --version` | ok: `runcpu --version` | n/a |
| Open source / Lean `lean4/4.33.1` | ok: Lean theorem smoke and `lake --version` with locale warnings | ok: Lean theorem smoke and `lake --version` | ok: Lean theorem smoke and `lake --version` | ok: Lean theorem smoke and `lake --version` | n/a |
| Open source / Lean `lean4/4.34.1` | ok: theorem/run smoke, Lean/Lake versions and module load/unload; locale warnings | ok: theorem/run smoke, Lean/Lake versions and module load/unload | ok: theorem/run smoke, Lean/Lake versions and module load/unload | ok: theorem/run smoke, Lean/Lake versions and module load/unload | n/a |
| Open source / Lean `lean4/4.36.0` | ok: theorem/run smoke, Lean/Lake versions and module load/unload | ok: theorem/run smoke, Lean/Lake versions and module load/unload | ok: theorem/run smoke, Lean/Lake versions and module load/unload | ok: theorem/run smoke, Lean/Lake versions and module load/unload | n/a |
| Open source / SCons `scons/4.11.1` | blocked: SCons requires Python 3.7+, EL7 provides 3.6 | ok: C build smoke; the module's `scons` helper runs it with `python3.12` because the default `python3` is 3.6 | ok: C build smoke with Python 3.9 | ok: C build smoke with Python 3.12 | n/a |
| Open source / Bazel `google/bazel/9.3.3` | blocked: GLIBC/libstdc++ ABI newer than EL7 | ok: minimal `genrule` build | ok: minimal `genrule` build | ok: minimal `genrule` build | n/a |
| Open source / Verilator `verilator/5.054` | blocked: EL8-built binary requires newer `libstdc++` ABI than EL7 | ok: Verilator 5.054 `-Wall` lint and two-module `--binary --no-timing` build/run | ok: Verilator 5.054 `-Wall` lint and two-module `--binary --no-timing` build/run | ok: Verilator 5.054 `-Wall` lint and two-module `--binary --no-timing` build/run | n/a |
| Open source / Yosys `yosys/0.71` | blocked: EL8-built binary requires GLIBC 2.26/2.27 and newer libstdc++ ABI than EL7 | ok: Verilog synthesis with ABC and JSON output | ok: Verilog synthesis with ABC and JSON output | ok: Verilog synthesis with ABC and JSON output | n/a |
| Open source / SystemC `systemc/3.0.3` | blocked: system GCC 4.8 lacks C++17 | ok: C++17 `sc_main` build/run, `sc_version` 3.0.3-Accellera | ok: C++17 `sc_main` build/run, `sc_version` 3.0.3-Accellera | ok: C++17 `sc_main` build/run, `sc_version` 3.0.3-Accellera | n/a |
| Open source / OpenROAD `openroad/2026.11.21-782e022b7698` | blocked: EL8-built binary requires GLIBC 2.23/2.28 | ok: version 26Q4-2499-g782e022b76 and Tcl execution smoke | ok: version and Tcl execution smoke | ok: version and Tcl execution smoke | ok: OpenROAD 782e022b main window via EL9 runtime and `container gui` |
| Open source / OpenROAD `openroad/2026.12.11-8b6347ca073c` | blocked: EL8-built binary requires GLIBC 2.23/2.28 | ok: version 26Q4-3630-g8b6347ca07 | ok: version 26Q4-3630-g8b6347ca07 | ok: version 26Q4-3630-g8b6347ca07 | ok: OpenROAD 8b6347ca main window via EL9 runtime and `container gui` |
| Open source / LLVM `llvm/22.1.8` | blocked: official binary requires newer GLIBC/libstdc++ ABI than EL7 | blocked: official binary requires GLIBC 2.34 / newer libstdc++ | blocked: official binary requires `GLIBCXX_3.4.30` | ok: `clang` compiles/runs a C smoke | n/a |
| Open source / LLVM `llvm/23.1.6` | blocked: official binary requires GLIBC 2.27/2.34 | blocked: official binary requires GLIBC 2.29/2.34 | blocked: official binary requires `GLIBCXX_3.4.30` | ok: `clang`/`clang++` 23.1.6 compile/run C and C++ smokes | n/a |
| Open source / LLVM `llvm/23.1.7` | blocked: official binary requires GLIBC 2.27/2.34 | blocked: official binary requires GLIBC 2.34 | blocked: official binary requires `GLIBCXX_3.4.30` | ok: `clang --version` 23.1.7 | n/a |
| Open source / RISC-V GNU Toolchain `riscv/2026.10.29` | blocked: official Ubuntu 24.04 binary requires newer GLIBC | blocked: official binary requires GLIBC 2.32-2.38 | blocked: official binary requires GLIBC 2.36/2.38 | ok: GCC 16.1.0 compiles a statically linked ELF64 RISC-V executable | n/a |
| Open source / RISC-V GNU Toolchain `riscv/2026.12.08` | blocked: official Ubuntu 24.04 binary requires newer GLIBC | blocked: official binary requires GLIBC 2.36 | blocked: official binary requires GLIBC 2.36 | ok: GCC 16.1.0 `--version` | n/a |
| Open source / Z3 `z3/5.4.1` | blocked: EL8-built binary requires GLIBC 2.25/2.26 | ok: SMT solve and C API compile/run smoke | ok: SMT solve and C API compile/run smoke | ok: SMT solve and C API compile/run smoke | n/a |
| Open source / Z3 `z3/5.5.0` | blocked: EL8-built binary requires GLIBC 2.25/2.26 | ok: SMT solve `sat ((x 9))` | ok: SMT solve `sat ((x 9))` | ok: SMT solve `sat ((x 9))` | n/a |
| Open source / CIRCT firtool `firtool/1.164.0` | blocked: Z3/official firtool ABI newer than EL7 | blocked: official firtool binary requires GLIBC 2.38 | blocked: official firtool binary requires GLIBC 2.36/2.38 and `GLIBCXX_3.4.30` | ok: `CIRCT firtool-1.164.0` version and FIRRTL-to-SystemVerilog adder smoke | n/a |
| Open source / CIRCT firtool `firtool/1.165.0` | blocked: official firtool ABI newer than EL7 | blocked: official firtool binary requires `GLIBC_ABI_DT_RELR` | blocked: official firtool binary requires `GLIBC_ABI_DT_RELR` | ok: `firtool --version` (LLVM 24.0.0git) | n/a |
| NVIDIA / CUDA Toolkit `cuda/13.3.1` | ok: `nvcc` compiles a CUDA object with locale warnings | ok: `nvcc` compiles a CUDA object | ok: `nvcc` compiles a CUDA object | ok: `nvcc` compiles a CUDA object | n/a |
| NVIDIA / CUDA Toolkit `cuda/13.5.0` | ok: `nvcc` V13.5.37 compiles and links a CUDA program | ok: `nvcc` V13.5.37 compiles and links a CUDA program | ok: `nvcc` V13.5.37 compiles and links a CUDA program | ok: `nvcc` V13.5.37 compiles and links a CUDA program | n/a |
| NVIDIA / CUDA Toolkit `cuda/13.5.1` | ok: `nvcc` V13.5.79 compiles and links a CUDA program | ok: `nvcc` V13.5.79 compiles and links a CUDA program | ok: `nvcc` V13.5.79 compiles and links a CUDA program | ok: `nvcc` V13.5.79 compiles and links a CUDA program | n/a |
| MathWorks / MATLAB `R2026a` Update 4 | partial: `matlab -h` works; licensed runtime still requires newer GLIBC | partial: `matlab -h` works; no shared MATLAB license proof for container users | partial: `matlab -h` works; no shared MATLAB license proof for container users | partial: `matlab -h` works; no shared MATLAB license proof for container users | blocked: MATLAB desktop requires site-approved shared license or network license configuration |
| Open source / TeX Live 2026 package set `texlive/2026` | partial: `pdflatex` generates a PDF with locale warnings; bundled Biber 2.22 is blocked by its embedded Perl/PAR runtime | ok: `pdflatex` and Biber 2.22 generate a bibliography PDF | ok: `pdflatex` and Biber 2.22 generate a bibliography PDF | ok: `pdflatex` and Biber 2.22 generate a bibliography PDF | n/a |
| Accellera / UVM `uvm/2020.3.1` | ok: source library paths visible with locale warnings | ok: source library paths visible | ok: source library paths visible | ok: source library paths visible | n/a |
| Accellera / UVM `uvm/2020.3.2` | not yet validated | ok: Xcelium 26.09 `xrun -uvmhome -uvmnocdnsextra` hello test prints Accellera:1800.2:UVM:2020.3.2, 0 UVM errors | ok: same Xcelium 26.09 UVM hello test | ok: same Xcelium 26.09 UVM hello test | n/a |

Update this matrix after each software install, modulefile publication, or
container dependency fix. Do not use pyrito or the NAS installation container as
evidence for runtime dependency support.

## Open MPI Compatibility Runtimes

Open MPI 4.0.5 and 4.0.7 are installed alongside the newer general-purpose
releases for LS-DYNA compatibility. Both were built in the NAS EL8 administration
container with GCC 8.5 and Intel IFX 2026.1, using internal libevent, hwloc, and PMIx.
All three Fortran interfaces (`mpif.h`, `use mpi`, `mpi_f08`) are enabled.
Both modules load `intel/compiler-rt/2026.1.0` for the Fortran shared libraries;
this is a compiler runtime dependency, not Intel MPI. Open MPI and Intel MPI
modules are mutually exclusive.

Maintained EL8/EL9/EL10 validation compiled and ran separate C and `mpi_f08`
two-rank allreduce programs, checked library resolution, and verified module
unload, system Tcl, and SSH. The run command was
`mpirun --mca btl self,vader,tcp -np 2 <program>`. This is single-host
communication evidence, not multi-node network or scheduler validation.

## LS-DYNA Validation

The AVX2 evidence covers all eight double-precision `aocc500` and `ifx252`
MPP/HYB standalone and sharelib packages. AOCC packages use Open MPI 4.0.7;
IFX packages use Open MPI 4.0.5. All eight AVX-512 packages retain Intel MPI
2021.18, but no AVX-512 solve was attempted on the AVX2-only management host.
All 16 modules passed inspection/load/unload, default selection, MPI-family
switching, and path checks. Unsupported-CPU rejection was checked separately
from solver execution.

Each installed AVX2 module was shown, displayed, loaded, and used to run the
same two-element elastic cantilever in maintained EL8/EL9/EL10 containers on
the management host. The command was
`mpirun --bind-to none --mca btl self,vader,tcp -np 2 ls-dyna i=elastic.k ncpu=<threads> memory=20m`,
with `OMP_NUM_THREADS=<threads>`; MPP used one thread per rank and HYB used
two. Library resolution was checked against each variant's required Open MPI
prefix. The modules load the private Ansys license module. The AOCC MPP builds
additionally require the maintained images' `libomp.x86_64` package.

All 24 runs checked out `dyna`, reported normal termination beyond the
requested 0.0001-second final time, produced nonempty `d3plot` files, and had
finite positive energies with energy balance within 1%. The smoke model uses
fully integrated elastic solids and a 0.5 timestep scale. This validates local
licensed execution, not multi-host MPI, large-model scaling, or AVX-512.
Standalone clients may warn that an optional `ansysli_msgs.xml` language file
is absent; the warning did not prevent checkout or completion. Vendor trees
were not patched. No graphical application is included in these packages.

Single-precision R17.0.1 modules are named
`R17.0.1-single-<isa>-<compiler>-<intelmpi|openmpi>-<mode>[-sharelib]`.
All 16 AVX2 single-precision variants (AOCC/IFX, Intel MPI 2021.18 or the
compiler-matched Open MPI 4.0.7/4.0.5, MPP/HYB, standalone/sharelib) ran the
same licensed two-rank elastic cantilever in EL8/EL9/EL10: 48 normal
terminations, `dyna` checkout, final time at least 0.0001 seconds, nonempty
`d3plot`, positive total energy, and energy ratio 1.00037. Intel MPI runs used
`I_MPI_FABRICS=shm mpiexec -bootstrap fork -n 2`; Open MPI runs used the
double-precision command above. HYB used two threads per rank and `d3hsp`
reported single precision (I4R4). The 16 AVX-512 single-precision variants
passed module load and dynamic-library resolution in EL8/EL9/EL10, and the
launcher correctly refused execution on the AVX2-only host; no AVX-512 solve
has been run.

The eight double-precision AVX-512 Open MPI variants
(`R17.0.1-avx512-<compiler>-openmpi-<mode>[-sharelib]`, Open MPI 4.0.5 for IFX
and 4.0.7 for AOCC) passed module load and dynamic-library resolution in
EL8/EL9/EL10, and the launcher refused execution on the AVX2-only host. No
AVX-512 solve has been run.

## Ansys Fluids Validation

`ansys/fluids/2026R1` exposes curated launchers for the 2026 R1 Fluids
release; see the parent repository's `docs/ansys-fluids.md`. Each maintained
EL8/EL9/EL10 image ran the same shell smoke from the module:

- Fluent `3ddp -g -t2`: imported the CFX `StaticMixer.def` volume mesh, set
  2 m/s on both velocity inlets, initialized, ran 40 iterations, reported
  inlet/outlet mass flow (net 0.0439 kg/s of 3.46 kg/s inflow), and wrote
  case/data files;
- Fluent Meshing `3d -meshing -g -t1`: read the vendor surface-mesh template;
- CFX `cfx5solve -par-local -partition 2` on `StaticMixer.def`: finished
  normally and wrote a result file;
- help or version paths for `cfx5pre`, `cfdpost`, `cfxtg`, `polyflow`,
  `polydata`, `polymat`, `icemcfd`, `ensight`, `forte`, `systemcoupling`, and
  `optislang`.

All 42 checks passed. Licensed runs checked out `cfd_base` and
`cfd_solve_level*` from the module-configured endpoint. The EL9 GUI smoke
displayed Fluent with the StaticMixer mesh rendered, Workbench, CFX-Pre,
CFD-Post, TurboGrid, EnSight, ICEM CFD, Forte, Reaction Workbench (`chemkin`),
FENSAP-ICE, and optiSLang through `container gui`. First-run theme and news
dialogs appeared and are not failures. `runwb2` and other GUI-only launchers
abort without a display. Polyflow has no standalone GUI; it is driven from
Workbench and its shell commands.

Image requirements: full `libcurl` (replacing `libcurl-minimal`), `libpsl`,
and `libnsl2` for the vendor installer prerequisite check; `libglvnd-opengl`
on EL8/EL9 for Fluent's `libOpenGL.so.0`; `libxkbfile` for EnSight; and
`graphviz` for optiSLang workflow layout. EL7 loads the module, but Fluent
requires GLIBC 2.25/2.27; vendor trees were not patched.

## XRT Development Validation

The four XRT SDKs are Linux x86_64 EL8 builds: the AMD 2025.1 binary RPM
and pinned official source releases for AMD 2025.2, 2026.1, and 2026.2
(`202620.2.26.149`, the 2026.2 DC release tag). Load the
matching `amd/<release>` module; it sets `XILINX_XRT`. The maintained
AlmaLinux 8 image includes Boost 1.66 system/filesystem/program-options,
protobuf, OpenCL headers/ICD loader, and UUID development headers.

Validation through `container run --os almalinux8` covers:

- `module show`, `display`, `load`, and `unload`;
- `xclbinutil --version` and an offline xclbin user-metadata write/read;
- C++17 compilation and execution using `xrt::uuid` and the
  `xrt/experimental/xrt_version.h` version-query API, linked with
  `-lxrt_coreutil -luuid`;
- OpenCL host compilation/linking with `-lxilinxopencl`; platform queries
  report `CL_DEVICE_NOT_FOUND` because no FPGA is present;
- `python3 -c 'import pyxrt'` with the EL8 Python 3.6 ABI;
- system Tcl, SSH configuration parsing, and unchanged Vivado/Vitis version
  commands after adding the XRT library directory.

CMake `find_package(XRT CONFIG REQUIRED)` and
`XRT::xrt_coreutil` compile/link/run also pass in the EL8 build container.
The 2026.1 upstream install omits `xrt/detail/version-git.h`, referenced by
the internal `xrt/detail/version.h`; use the exported version-query API
instead of that internal build header. Vendor files are not patched.

These are development-only installations. No FPGA kernel drivers, DKMS,
firmware, services, or board-management executables are installed. Hardware
execution, deployment configuration, and non-EL8/Python ABIs are not validated.
For 2026.2 on EL9/EL10, `xclbinutil` needs OpenSSL 1.1 `libcrypto.so.1.1`
(and Boost 1.66 on EL9), `pyxrt` is built for Python 3.6, and the images
lack `uuid/uuid.h`; use the EL8 runtime for XRT development.

## Protium X3 Notes

- IXCOM 26.07's own support matrix (`doc/wxeinstallZ3/Supported_GCC_Compiler_and_Use_Model.html`)
  lists PTM 26.02.000 and later, Xcelium 26.03.001 and later, and Xcelium
  25.09.009 and later as supported with IXCOM 26.07.000, which supports only
  GCC 12.4 (Xcelium 26.03 bundles `cdsgcc` 12.4). The PTM 26.02 KPNS
  documents IXCOM 25.08 only with the `-disableObjModule` objmod workaround.
- The SA/IXCOM flow imports `dbFiles/smnet.db` with `sqlite3`; the EL8/9/10
  runtime images install `sqlite` for it.
- `ProtiumProfiler.sh` on PATH is a site launcher in the modulefiles helpers.
  It adds PTM's `tools.lnx86/lib/64bit` (bundled `libffi.so.7`; EL8 ships only
  `libffi.so.6`) for the Profiler child only. The bundled Python 3.6.1 lacks
  `lzma`, so pandas prints a harmless warning.
- `genWave` (FullVision capture to waveform) starts with `#!/usr/bin/env python`.
  The EL8 images select `/usr/bin/python3` through `alternatives`, and the
  EL9/EL10 images install `python-unversioned-command`. Without an unversioned
  `python`, `env` reports `Permission denied`, not "not found", because
  `amd/2025.2` (a PTM dependency) puts Vitis `functional_suite/hil`, which holds
  a `python` directory, at the front of PATH.
