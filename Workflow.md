remotes

channels
nixpkgs
origin

Sync with upstream master

```
git fetch nixpkgs
git checkout master
git reset --hard upstream/master  
git push origin master --force 
```

`fetch channels`

get current commit for NixOS

```
john@n1 ~/p/nixpkgs (master)> nixos-version
17.03.1819.7eb1a42de4 (Gorilla)
```

delete local branch

`git branch -D local`

checkout commit from nixos

`git checkout -b local 7eb1a42de4`

