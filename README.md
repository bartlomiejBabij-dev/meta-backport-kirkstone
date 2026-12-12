# meta-backport-kirkstone

Security backports for Yocto 4.0 (kirkstone), which is past its community end of life, with the evidence for every patch written into the patch itself.

[Browse the CVE index](CVE-INDEX.md) by recipe and version, or see [the curl 7.82.0 example](recipes-support/curl/files/CVE-2026-8924.patch). For `CVE-2026-8924`, upstream test 1629 failed before the patch and passed after it in our native x86-64 reference build. We did not test a device.

**Want a free check?** Email one CVE ID, recipe name and version you can share to <contact@patchprovenance.com>. No build report needed. [PatchProvenance](https://patchprovenance.com/) also offers paid reviews of a full image.

We measured **142 (package, CVE) pairs** in 14 base packages at the versions OE-core kirkstone builds (revision `9687b9409d3a`), each with a fix commit named by a public source (vulnerability data of 2026-11-19). **91** have a patch in this layer that passes the same pipeline; 5 more are applied but compile to nothing in our reference build configuration (the settings we used to build and test each package), and 46 stay open. The layer holds 108 patches for 13 recipes.

A patch is kept only when it applies after the recipe's own patches and the earlier patches of the series, the series builds, the package's tests give the same result as without it, the sanitizers report nothing new and the compiled code changes. See [BENCHMARK.md](BENCHMARK.md) for the full result and its limits, and [catalog-kirkstone.json](catalog-kirkstone.json) for every pair.

## Use

In a kirkstone build directory:

```sh
git clone https://github.com/bartlomiejBabij-dev/meta-backport-kirkstone.git ../meta-backport-kirkstone
bitbake-layers add-layer ../meta-backport-kirkstone
```

Build, then run `cve-check`: every CVE this layer patches is listed as Patched, because each patch names its CVE in its `CVE:` tag. Patched means a patch is applied; what it proves is its evidence level.

Each `.bbappend` names the recipe version its patches were judged on (curl_7.82.0.bbappend, expat_2.5.0.bbappend, glibc_2.35.bbappend, gnutls_3.7.4.bbappend, libarchive_3.6.2.bbappend, libpng_1.6.39.bbappend, libxml2_2.9.14.bbappend, nghttp2_1.47.0.bbappend, openssh_8.9p1.bbappend, openssl_3.0.19.bbappend, sqlite3_3.38.5.bbappend, systemd_250.14.bbappend and util-linux_2.37.4.bbappend). With another version BitBake reports the `.bbappend` as dangling, and nothing was judged for that version. The patches were judged on the recipes of OE-core `9687b9409d3a` with their own patches; an older kirkstone revision may carry fewer of them, and a patch may then not apply.

## What every patch says

- `CVE:` the CVE it fixes, as `cve-check` reads it.
- `Upstream-Status: Backport [...]`: where the fix comes from.
- `Backport-Evidence:` its evidence level, its source, where it was judged and what BitBake did with it.
- `Signed-off-by:` the placeholder `Signed-off-by: backport-saas demo <noreply@backport-saas.invalid>`. It is not a real sign-off: whoever takes a patch into a product or upstream replaces it with their own (Developer Certificate of Origin).

## Evidence levels of the patches that pass

| Level | Pairs |
|---|---|
| 1: the fix's own test fails before the patch and passes after it | 12 |
| 2: tests execute the changed lines and pass, no sanitizer report | 54 |
| 3: no test executes the changed code | 21 |
| coverage not measured | 4 |

Level 1 includes the pairs proven by a sanitizer: the fix's own test passes without the patch too, but the sanitizer reports a memory error before the patch and nothing after it. Level 2 counts a pair as soon as one changed line was executed. Only the pipeline sets a level; a model's or a reviewer's opinion never raises one.

| Source of the patch | Pairs |
|---|---|
| upstream commit, no model | 42 |
| distribution patch | 35 |
| port by a language model | 14 |

A source is chosen by a fixed rule: the upstream commit that applies unchanged, then a distribution's patch, then a port made by a language model, labelled as such in its header.

## How the packages were built

Natively on x86-64, from the source of each recipe with the recipe's own patches, with the upstream build system and a few options of ours: that is our reference build configuration, not a product's `PACKAGECONFIG`. A patch is active or inactive in that configuration.

| Package | Configure |
|---|---|
| curl | `autoreconf -fi && ./configure --with-openssl --with-libpsl --with-libssh --disable-ldap --without-brotli --without-zstd --without-nghttp2 --without-libidn2 --without-librtmp` |
| expat | `autoreconf -fi && ./configure --without-docbook` |
| glibc | `sed -i -e 's#OECORE_KNOWN_INTERPRETER_NAMES##' elf/readlib.c && find . -name configure -exec touch {} + && mkdir -p build && cd build && ../configure --prefix=/usr --disable-werror` |
| gnutls | `GTKDOCIZE=true autoreconf -fi && ./configure --disable-doc --disable-libdane --disable-guile --disable-rpath --enable-openssl-compatibility --enable-local-libopts --with-idn --with-included-libtasn1 --without-p11-kit --without-tpm` |
| libarchive | `autoreconf -fi && ./configure` |
| libpng | `autoreconf -fi && ./configure` |
| libxml2 | `autoreconf -fi && ./configure --without-python` |
| nghttp2 | `autoreconf -fi && ./configure --enable-lib-only` |
| openssh | `autoreconf && ./configure` |
| openssl | `./Configure` |
| sqlite3 | `./configure` |
| systemd | `meson setup build -Dmode=release -Dman=false -Dhtml=false` |
| util-linux | `GTKDOCIZE=true autoreconf -fi && ./configure --disable-makeinstall-chown --disable-makeinstall-setuid --without-python --without-systemd` |

## Limits

- A measurement, not a statement of readiness: nobody reviewed the patches for deployment, and none ran on target hardware.
- Closed means a patch passes this pipeline, not that a vulnerability is gone from anyone's product. Whether a CVE concerns a product depends on its configuration and use.
- One release, one point in time. The pairs and version ranges come from public vulnerability data; its errors carry over.

## Licence

MIT for the metadata of the layer and these documents; every patch stays under the licence of the project it changes. See [LICENSE](LICENSE).

## Contact

PatchProvenance: <https://patchprovenance.com>, <contact@patchprovenance.com>. The layer and the benchmark are free; a paid audit cuts the layer to one image and writes the report and a draft VEX document for it.
