https://copilot.microsoft.com/shares/5udRhGn1pNMC6ZgkUfepC

ip addr show (get the ip address of your machine after connecting your machine to internet using iwctl)

hard as shit

use usb live installation with archiso

create partition by using fdisk or cfdisk (better with ui)(2 partition)

p1 = 512mb type efi boot
p2 = rest of space (linux filesystem)

run iwctl to configure temporary wifi connectivity in the live usb

perform disk formatting of the partitioned disk

p1 efi boot disk will be formatted with fat32
`mkfs.fat -F32`
p2 will either be ext4 or btrfs
- btrfs is better if you want to utilize built in snapshots, but a bit complicated to setup
`mkfs.btrfs` 
`mkfs.ext4`

now we will setup the mounts
- mounts is basically the process of setting up the hardware storage layer with the software side of partitions