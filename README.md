<div align="center">
  <a href="https://quanux.org/HiveDB"><img src="assets/hivedb-hero-terminal.svg" width="100%" alt="QuanuX HiveDB · Ordered ingress · Check the capture clock before publishing."></a>
  <img src="assets/hivedb-pillars-matrix.svg" width="100%" alt="Input · 101, 101, 104 · Equal stamps are valid → Counterexample · 101, 104, 103 · Ingress moves backwards → Decision · Reject batch · Inspect the capture clock">
  <img src="assets/hivedb-formal-specs.svg" width="100%" alt="HiveDBOrderedIngress · HiveDB::ordered_ingress · CMake 3.31+   /   POSIX">
</div>

<div align="center">

# QuanuX HiveDB · Ordered ingress

**Did the capture clock go backwards?**

[Worked example](#worked-example) · [Install](#rolling-install) · [Build from source](#build-from-source) · [HiveDB core](https://github.com/QuanuX/HiveDB) · [Downloads](https://quanux.org/HiveDB#install)

</div>

Several updates may share the same ingress timestamp. A decreasing timestamp within the batch calls the capture clock into question. This optional admission policy gives the host a way to catch that condition while preserving out-of-order exchange updates.

## Worked example

An incoming batch stamped `101, 101, 104` passes the ordering rule. Changing it to `101, 104, 103` fails. If it is exchange timestamps that arrive as `101, 104, 103` while ingress stays ordered, the ordering rule still passes.

[Admission policy](plugins/modules/ordered_ingress.c) · `HIVEDB_ADMISSION_V1` · D02

The check is local to a single batch. Persist a last-seen clock value in the application if a cross-batch invariant matters. Activation requires a writer runtime. A successful policy decision still requires native publication before acknowledgment.

## Rolling install

This selection builds **HiveDBOrderedIngress 0.2.0** in the HiveDB rolling distribution. The RC4 bundle pairs the 0.2.0 extensions with the 0.1.0 native SDK. On Linux or macOS, provide CMake 3.31+, a C++26 toolchain and the [prerequisites below](#build-from-source).

```sh
conda create -n hivedb --override-channels -c QuanuX/label/rolling hivedb
conda activate hivedb
hive-plugins install --plugin ordered_ingress
```

This installs the module. The writer host must load the file explicitly. To install the host separately, use `hive-plugins install --plugin writer_runtime`. Use the paths printed by the installer if your prefix or release changes. To select this frozen beta in a fresh environment, use `-c QuanuX/label/beta hivedb=0.2.0rc4` in place of the rolling channel and package above.

## Build from source

This component requires HiveDBPluginApi 0.2.0 EXACT CONFIG. Use `prerequisites` for the installed prefixes separated by semicolons and `prefix` for a new installation directory.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$prefix" -DCMAKE_PREFIX_PATH="$prerequisites"
cmake --build build --parallel
cmake --install build
```

Import the module target in a consuming project and resolve its installed file for your host. The example sets a path for an existing executable target named `review`.

```cmake
find_package(HiveDBOrderedIngress 0.2.0 EXACT CONFIG REQUIRED)
target_compile_definitions(review PRIVATE
  "HIVE_MODULE_PATH=\"$<TARGET_FILE:HiveDB::ordered_ingress>\"")
```

Keep this prefix separate from earlier combined HiveDBPlugins installations. Use a consistent core mode and compatible toolchain across linked packages.

## Ownership and license

**Copyright © 2026 QuanuX.** QuanuX develops and maintains HiveDB and does not accept outside contributions.

QuanuX licenses this component under the [GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`). See [NOTICE](NOTICE) for attribution.
