# wheels

Stopgap CPython 3.15 wheels for packages that do not publish them yet
(manylinux x86_64 and aarch64, macOS arm64):

| Package | Version | Upstream tracking issue |
|---|---|---|
| h5py | 3.16.0 | [h5py/h5py#2993](https://github.com/h5py/h5py/issues/2993) |
| numcodecs | 0.17.1 | [zarr-developers/numcodecs#874](https://github.com/zarr-developers/numcodecs/issues/874) |
| nutpie | 0.16.11 | [pymc-devs/nutpie#380](https://github.com/pymc-devs/nutpie/issues/380) |

```sh
uv pip install --find-links https://github.com/macobo/wheels/releases/expanded_assets/cp315 ...
```

Each package has a manually triggered workflow that builds an upstream ref, tests the
wheels and uploads them to the `cp315` release, replacing files of the same name:

```sh
gh workflow run h5py.yml        # add -f ref=<tag or commit> to build another ref
gh workflow run numcodecs.yml
gh workflow run nutpie.yml      # after numcodecs: its test installs that wheel
gh workflow run check.yml       # installs all three from the release and runs a smoke test
```

Once upstream publishes cp315 wheels, drop the `--find-links`.
