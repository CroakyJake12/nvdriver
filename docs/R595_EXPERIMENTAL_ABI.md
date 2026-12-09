# Experimental R595 UVM bridge ABI

This opt-in (`NV_RS_UVM_R595=1`) is a layout-compatibility experiment, not a supported runtime or production profile. Default R580 declarations are unchanged.

Against Linux 7.0.0-44-generic headers and NVIDIA 595.99.02 stock modules, strict conformance is 79/79 imported-symbol CRCs with 79/79 Rust-backed handlers (the internal `nv_rs_uvm_iface_retain_channel` FFI gained appended BAR0/doorbell-offset/token out-params, updated on both sides). Matching declarations do not by themselves establish semantic ABI compatibility or CUDA functionality; no physical GPU was attached for the conformance run.

## RetainChannel doorbell metadata (genuine, fail-closed)

`nvGpuOpsRetainChannel` in stock 595.99.02 fills `UvmGpuChannelInstanceInfo` (offsets: resourceCount 0x438, clearFaultedToken 0x440, pChramChannelRegister 0x448, workSubmissionOffset 0x450, workSubmissionToken 0x458, smcEngineId 0x45c) and stock `nvidia-uvm.ko` copies those fields into its channel struct. This bridge now does the same for the doorbell pair:

- `workSubmissionOffset` = the VA space GPU's own BAR0 mapping + the architecture doorbell offset (`0x810090` for legacy GV100, `0xbb0090` for GSP-RM Turing–Blackwell, per `kfifoGetUsermodeMapInfo` bases in `rmapi/gpu.rs`). It is a real MMIO register pointer, never a dummy.
- `workSubmissionToken` = the channel's genuine submit token (GV100: channel id; GSP-RM: runlist<<16 | chid, plus GB20x bit 30), computed by the Rust side only after verifying the channel belongs to the VA space's GPU. The GSP-RM path reuses `ga10x_objects::work_submit_token`, which also publishes the token in the error notifier as stock's retain-time control does.
- If BAR0, the offset, or the token cannot be genuinely established (unknown architecture such as Maxwell/Pascal, channel/GPU mismatch, out-of-range channel id, EDU guest), the bridge releases the retained slot and returns `NV_ERR_NOT_SUPPORTED` with a null retained channel. It never fabricates a pointer or token.

`pChramChannelRegister` and `clearFaultedToken` remain zero, exactly as in the proven R580 bridge path: the stock CHRAM HAL offset (`kfifo` HAL slot used at +0x218 with sub-indices 0xe/0xb) is not established in this tree, so inventing it would be fabrication. Fault-clear via CHRAM is a documented remaining limitation.

## Capabilities that stay honestly zero

- P2P `bar1PcieAtomics[2]`: the driver does not establish PCIe BAR1 atomics capability, so the bytes stay zero (the Rust handler writes only the R580 64-byte prefix).
- Copy-engine `scrub` bit: fast scrub is not implemented; the bit stays zero (Rust flags occupy bits 0..8 only).
- Localized PMA statistics (`*Localizable[2]`): this driver never localizes PMA allocations (no localization support in the Rust PMA path), so zero counters are the genuine counts. The R580 PMA fields were already never populated by this bridge (`g_pma_stats` stays zero-initialized).

## Remaining qualification gaps

Do not install or deploy this branch. Before runtime qualification: attach a physical GPU in the isolated VM (V100 release from nouveau needs owner admin approval; see mission state), verify a retained channel's doorbell actually wakes the GPU under stock 595 UVM with a numerical CUDA result, validate PMA statistics under load, use exact reference userspace/kernel ABI, and independently qualify power/thermal limits and rollback. The pre-existing bridge `ChannelAllocate` doorbell offset is hardcoded to the Volta value and is wrong for GSP-RM GPUs; that is a separate R580-era limitation, not fixed here. GV100 HBM temperature remains unavailable in the legacy fallback until a genuine independently sampled hardware reading is implemented.
