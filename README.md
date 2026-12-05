# ONNX Runtime iOS pod mirror for Plutxus

Checksum-pinned mirror of Microsoft ONNX Runtime 1.30.0's iOS CocoaPods archive, distributed under the MIT license. This repository contains no Plutxus application code.

This is a temporary mirror for Plutxus EAS builds: the upstream download.onnxruntime.ai endpoint was presenting a TLS certificate for *.azureedge.net rather than its own hostname. TLS verification remains enabled.

## Download and integrity

The release asset is an unchanged copy of the repackaged ZIP published at https://github.com/memrynote/memry/releases/tag/ort-pod-1.30.0. It was not recompressed for this mirror.

- File: `pod-archive-onnxruntime-c-1.30.0.zip`
- Size: **63961131 bytes**
- SHA-256: `2646b471b99948da6b7f81f81f2514b3bc4c5a56466931a2ac4b9ffef462e34d`
- Download: https://github.com/Catalogea/plutxus-onnxruntime-mirror/releases/download/onnxruntime-c-1.30.0/pod-archive-onnxruntime-c-1.30.0.zip

The ZIP passes `unzip -t`. The device and simulator binaries were hashed directly and match the supplied hashes of the binaries in the original Microsoft ZIP:

| Binary | SHA-256 |
| --- | --- |
| ios-arm64 | `1a68904a1513ed02f4e3a7ea1162b1d341178b6df7a511a007062922765c88ec` |
| ios-arm64_x86_64-simulator | `030d4c27a87513217149b807e9a91fdf8f788982bed1d2c7d3ec9c89b3954509` |

The original upstream ZIP was reported as 63965603 bytes with SHA-256 `e6f1670c14406fd9f082bb400ab197a9b0a9646058ca6366e440642e2b54a2ea`. That original ZIP was unavailable during verification; this repackaged archive has a different ZIP hash but matching binary hashes. Headers and all other metadata were not individually compared against the unavailable original.

## License

Microsoft ONNX Runtime is licensed under the MIT license. The LICENSE file in this repository is copied verbatim from the LICENSE entry contained in the mirrored ZIP. The original archive, including its license and notices, is preserved unchanged as a release asset.

Upstream project: https://github.com/microsoft/onnxruntime
