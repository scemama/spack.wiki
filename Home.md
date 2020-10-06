Working in opam branch

* Added the `OpamPackage` class in `lib/spack/spack/build_systems/opam.py`
* Added the `OpamPackageTemplate` in `lib/spack/spack/build_systems/opam.py`
* Updated the `opam` package : made it extendable and add `OPAMROOT` and `opam init --no-setup` after creation
* Created the `opam-zmq` package for testing
* Created the `opam-ocaml` package. Doesn't work because it conflicts with the base compiler installed with opam