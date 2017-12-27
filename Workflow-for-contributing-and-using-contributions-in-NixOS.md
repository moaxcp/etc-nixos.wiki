remotes

* channels https://github.com/NixOS/nixpkgs-channels
* nixpkgs https://github.com/NixOS/nixpkgs
* origin your fork

Sync with upstream master

```
git fetch nixpkgs
git checkout master
git reset --hard nixpkgs/master  
git push origin master --force 
```

`git fetch channels`

get current commit for NixOS

```
john@n1 ~/p/nixpkgs (master)> nixos-version
17.03.1819.7eb1a42de4 (Gorilla)
```

delete local branch

`git branch -D local`

checkout commit from nixos

`git checkout -b local 7eb1a42de4`

update files

branch off master and cherry-pick changes into new branch (usually name of package being updated)
commit messages must match contributing standards.

`nix-build -A name`

From the top level of nixpkgs repo this will build your changes.