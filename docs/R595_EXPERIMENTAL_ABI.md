# Experimental R595 UVM bridge ABI

This opt-in (`NV_RS_UVM_R595=1`) is a layout-compatibility experiment, not a supported runtime or production profile. Default R580 declarations are unchanged.

Against Linux 7.0.0-44-generic headers and NVIDIA 595.99.02 stock modules, strict conformance improved from 75/79 to 79/79 imported-symbol CRCs. The overall gate remains failed: 78/79 Rust-backed handlers. The R595 RetainChannel wrapper deliberately returns NOT_SUPPORTED rather than returning a fabricated doorbell pointer or token. No physical GPU was attached or tested. P2P atomics and fast-scrub capability are not advertised. New localized PMA statistics remain zero; their live accounting is not implemented. Matching declarations do not establish semantic ABI compatibility or CUDA functionality.

Do not install or deploy this branch. Before runtime qualification, implement hardware-owned channel doorbell metadata with matching channel lifetime and GPU identity, validate actual PMA statistics, use exact reference userspace and kernel ABI, and independently qualify power/thermal limits and rollback. GV100 HBM temperature remains unavailable in the legacy fallback until a genuine independently sampled hardware reading is implemented.
