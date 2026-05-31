# mbuffer RPM packaging

This repository contains RPM packaging files for `mbuffer`.

## Supported targets

The package is intended to support all architectures on EL7 and newer compatible distributions.

`mbuffer` is written in C, so the generated binary RPM is architecture-specific.

## Layout

~~~~ {.text}
rpmbuild/
├── SOURCES/
│   └── prep-mbuffer.sh
└── SPECS/
    └── mbuffer.spec
~~~~

## Prepare sources

Run:

~~~~ {.bash}
./rpmbuild/SOURCES/prep-mbuffer.sh <VERSION>
~~~~ {.bash}

The script downloads the upstream source tarball with the corresponding version. Example output:

~~~~ {.text}
rpmbuild/SOURCES/mbuffer-20260511.tgz
~~~~

## Build source RPM

Run:

~~~~ {.bash}
rpmbuild \
  --define "_topdir $PWD/rpmbuild" \
  -bs rpmbuild/SPECS/mbuffer.spec
~~~~

Example source RPM:

~~~~ {.text}
rpmbuild/SRPMS/mbuffer-20260511-1.el10.src.rpm
~~~~

## Build with mock

Build the generated source RPM with the required target mock config:

~~~~ {.bash}
mock -r <target-mock-config> \
  --rebuild rpmbuild/SRPMS/mbuffer-<version>-1.<dist>.src.rpm
~~~~
