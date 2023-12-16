# ToDo List

- 2023.12.16 GPG key + sign for my commits = `Verified`. 

https://docs.github.com/en/authentication/managing-commit-signature-verification

- 2023.12.09 Relaxed requirements for 'libc6'  for installation on Debian 9 (Stretch) / Ubuntu 16.04 LTS (Xenial Xerus).

Current `Depends: libc6 (>= 2.27)`, set `Depends: libc6 (>= 2.23)`

```
docker pull debian:stretch-slim
  9.13, glibc 2.24  >>??? 2.19
    2.24-11+deb9u4 (main) [stretch]
    2.24-11+deb9u3 (main) [stretch]
    2.24-10 (main) [stretch]
```

```
docker pull ubuntu:16.04
  16.04
  Ubuntu 16.04 LTS     Xenial Xerus
    glibc was updated to the 2.23 release, binutils to the 2.26 release, and GCC to a recent snapshot from the GCC 5 branch (post GCC 5.3.0).
```

- 2023.12.09 Add tests for Debian 9 (Stretch) / Ubuntu 16.04 LTS (Xenial Xerus).

- 2023.12.16 Building in Docker container. Use https://github.com/tsaarni/docker-deb-builder.

- 2023.12.16 GPG sign for deb-packages.

- 2023.12.09 Make rpm-packages for all 3 (three) `snx` versions. Use building in Docker container.

- 2023.12.16 GPG sign for rpm-packages.

- 2023.12.16 Building deb/rpm in 6 parallel processes.

- 2023.12.16 Use GitHub CI for auto-build.

- 2023.12.16 Use GitHub CI for auto-test.

- 2023.12.16 Use GitHub CI for auto-build and publish new **Release**.

- 2023.12.16 Set GitHub badges: `Build master:`, `Test master:`, `Last version:`.
