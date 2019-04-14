* [vboxmanage list vms](#wiki-vboxmanage-list-vms)
* [vboxmanage clonevm](#wiki-vboxmanage-clonevm)
* [vboxmanage export](#wiki-vboxmanage-export)
* [vboxmanage import](#wiki-vboxmanage-import)

---
## vboxmanage list vms
```
$ vboxmanage list vms
"Ubuntu" {e2848d70-b164-4ed8-afc2-a3e39e82c51c}
"Ubuntu-server" {004a3387-330d-4e36-8225-8e85dfdafda7}
"Tails" {c1692d35-75fa-4668-a0f1-7bfb076a585a}
```

## vboxmanage clonevm
Clone "Ubuntu-18.04-template" vm and name new vm "my-ubuntu"
```
$ vboxmanage clonevm --register Ubuntu-18.04-template --name my-ubuntu
```

## vboxmanage export 
Export a local vm for use on another computer
```
$ vboxmanage export my-ubuntu -o my-ubuntu.ova
```

## vboxmanage import
Import an exported vm into Virtualbox on a different machine
```
$ vboxmanage import my-ubuntu.ova
```

