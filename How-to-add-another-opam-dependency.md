* Update [learn-ocaml.opam](https://github.com/ocaml-sf/learn-ocaml/blob/master/learn-ocaml.opam) and/or [learn-ocaml-client.opam](https://github.com/ocaml-sf/learn-ocaml/blob/master/learn-ocaml-client.opam)
* Run `opam pin remove add -n -y -k path learn-ocaml.0.x .`
* Run `opam pin remove add -n -y -k path learn-ocaml-client.0.x .`
* Run `opam install learn-ocaml learn-ocaml-client`
* (… or `opam install .`)
* Run `opam lock .`
* Run `meld --diff learn-ocaml.opam.locked --diff learn-ocaml-client.opam.locked` and review (update version; remove `"ocaml-base-compiler"`)
* Commit

Note: the list of packages to install for (client, server) is available in the log of [this GHA job](https://github.com/ocaml-sf/learn-ocaml/blob/v0.15.0/.github/workflows/build-and-test.yml#L56C1-L72).

See also: https://discuss.ocaml.org/t/are-there-best-practices-w-r-t-opam-install-locked/5741/1