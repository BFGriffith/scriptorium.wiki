 <h1 align="center"><code>/</code></h1>

```Shell
# show only the 1st Level of the directory tree starting at “root” /
tree / -L 1
```

| **`／`** | “**root**” |
|:-|:-|
| ⌘ `/bin` | essential command binaries |
| 🥾 `/boot` | system boot loader Files 🗂 |
| 💻 `/dev` | device Files |
| ⚙ `/etc` | Host‑specific system‑wide configuration Files 🗂 |
| 🏠 `/home` | Users’ personal home directories |
| 📚 `/lib` | shared Libraries＆kernel modules |
| 💿 `/media` | media Files such as CD‑ROM |
| 💾 `/mnt` | Temporarily “mounted” Filesystems 🗃 |
| 📦 `/opt` | Add‑on optional application software packages |
| 📁 `/proc` | Process＆kernel Automatically generated information Files |
| 🦸🏻‍♂️ `/root` | Home directory for `root` superuser |
| 📂 `/run` | Run‑time program data |
| 🗄 `/sbin` | System binaries |
| 🗃 `/srv` | Site‑specific data served by this system |
| ℹ️ `/sys` | Virtual‑directory providing information about the system |
| 🚮 `/tmp` | Temporary Files 🗂 |
| 💼 `/usr` | Read‑only user applications support data＆binaries Files 🗂 |
| 📊 `/var` | Variable data Files 🗂 expected to continuously change |

---

<h2 align="center">⽊ <code>／</code> ＝ “<strong>root</strong>” directory</h2>

### ⌘ `/bin` ＝ essential user command binaries
* `bash` shell
* `cat`
* `chmod`
* `cp`
* `date`
* `echo`
* `grep`
* `gunzip`
* `gzip`
* `hostname`
* `kill`
* `less`
* `ln`
* `ls`
* `mkdir` “make directory”
* `more`
* `mount`
* `mv`
* `nano` text‑editor
* `open`
* `ping`
* `ps`
* `pwd` “print working directory”
* `rm` remove
* `sh`
* `su`
* `tar`
* `touch`
* `unmount`
* `uname`
### 🥾 `/boot` ＝ system boot loader Files 🗂
> ⚠️ This directory contains essential Files required for starting a Linux system which should seldom if ever need to be modified, and should be locked to superuser privileges only. Detrimental modifications to these Files could make it impossible to run Linux without difficult repairs or a full system reinstall of the Linux distribution…
### 💻 `/dev` ＝ device Files 🗂
* `/dev/null`
> Many “device Files” are generated at boot time or even on the fly in this virtual directory… For example, if you plug in a new webcam or a USB pendrive into your machine, a new device entry will automagically be created in `/dev`
### ⚙ `/etc` ＝ Host‑specific system‑wide configuration Files 🗂
> While historically a SysAdmin “et cetera” dumping‑ground, this directory should more appropriately contain “Everything To Configure” because it should contain most, if not all, system‑wide configuration Files… For example, files that contain the name of your system, users and their passwords, the names of machines on your network as well as when＆where partitions on your hard disks should be mounted, etc. are all in this directory… Indeed, if you’re new to Linux, it may be best if you don’t mess around too carelessly in here…
* `crontab`
* `cups`
* `fonts`
* `fstab`
* `host.conf`
* `hostname`
* `hosts`
* `hosts.allow`
* `hosts.deny`
* `init`
* `init.d`
* `issue`
* `machine-id`
* `mtab`
* `mtools.conf`
* `nanorc`
* `networks`
* `passwd`
* `profile`
* `protocols`
* `resolv.conf`
* `rpc`
* `securetty`
* `services`
* `shells`
* `timezone`
### 🏠 `/home` ＝ Users’ personal home directories
* `/home/USERNAME`
* `/home/guest`
### 📚 `/lib` ＝ shared Libraries＆kernel modules
> “Libraries” are Files containing code that applications can use, such as to draw windows on your desktop, control peripherals, or send files to your hard disk, etc. There’re certainly more nested “lib” directories scattered around the Linux file‑system, but this one hanging directly off of `/` is special in that, among other things, it contains some all‑important kernel modules which act as “drivers” that make things like your video card, sound card, WiFi, printer, etc. function!
### 💿 `/media` ＝ media Files such as CD‑ROM
> This directory is where external storage devices will be automatically “mounted” when you plug them in and try to access them. As opposed to most of the other core Linux directories, `/media` has not been around since the 1970s or even earlier, mainly because inserting＆detecting storage‑devices (pendrives, USB hard‑disks, SD‑cards, external‑SSDs, etc.) on the fly, while a computer remains running, was not initially something early computers were capable of.
### 💾 `/mnt` ＝ Temporarily “mounted” Filesystems 🗃
> This is where you could manually “mount” storage devices or partitions… It’s not used very often nowadays.
### 📦 `/opt` ＝ Add‑on optional application software packages
> This is where software you compile (that is, which you build yourself from source‑code rather than install from distribution repositories) sometimes lands… Applications will end up in the `/opt/bin` directory and libraries in the `/opt/lib` directory.
* `opt/bin`
* `/opt/lib`
> NOTE: another place where applications＆libraries could end up in is `/usr/local`, but when software gets installed under `/opt` there should typically also be `/usr/local/bin`＆`/usr/local/lib` directories… However, what determines which software goes where is how the developers have configured that application’s files that control the compilation＆installation process.
### 📁 `/proc` ＝ Process＆kernel Automatically generated information Files
> This virtual directory contains information about your computer, such as information about its CPU as well as the kernel the Linux system is running. As with `/dev`, files and directories for processes stored in this directory can be generated when your computer starts, or on the fly as the system is running…
### 🦸🏻‍♂️ `/root` ＝ Home directory for `root` superuser `SysAdmin`
> This is the home directory of the “superuser” (also known as the “Administrator”) of the Linux system. It’s separate from the rest of the users’ home directories for prudent security reasons, so should not be messed with unless you know what you’re doing. Keep your users’ stuff in their own directories and as little as possible installed or modified with root privileges!
### 📂 `/run` ＝ Run‑time program data
> System processes use this directory to store temporary data that should not be messed with.
### 🗄 `/sbin` ＝ System binaries
> Similarly to `/bin`, `/sbin` contains applications for the superuser (hence the initial “s”), however other users can use these applications with the `sudo` command that temporarily concedes superuser powers on many Linux distributions… `/sbin` typically contains tools that can install things, delete things, or format things. As you can imagine, many of these commands could be extremely perilous if used improperly, so make sure you know what you’re doing if you mess with them!
* `fdisk`
* `fsck`
* `getty`
* `halt`
* `ifconfig`
* `init`
* `mkfs`
* `mkswap`
* `reboot`
* `route`
### 🗃 `/srv` ＝ Site‑specific data served by this system
* `/srv/http` ＝ a typical container directory for a web‑server that could include various sites’ Files 🗂
* `/srv/www` ＝ a typical container directory for a web‑server that could include various sites’ Files 🗂
* `/srv/ftp` ＝ a typical container directory for FTP “File‑Transfer Protocol” server Files 🗂
### ℹ️ `/sys` ＝ Virtual‑directory providing information about the system from connected devices
> In some cases the superuser can also use these files to manipulate those devices with advanced configurations, though this is risky and should not be attempted by novices.
### 🚮 `/tmp` ＝ Temporary Files 🗂
> This directory typically contains Files placed there by applications that a user is running… These Files＆directories often (though not always) contain data that an application doesn’t need immediately, but may need later on. Notably though, users can also typically use `/tmp` to store their own temporary files because `/tmp` is one of the few directories hanging off `/` that users can actually interact with without becoming superuser or temporarily adopting that privilege.
### 💼 `/usr` ＝ Read‑only user applications support data＆binaries Files 🗂
* `/usr/bin` ＝ most user commands
* `/usr/include` ＝ standard include Files for `C` code
* `/usr/lib` ＝ `obj`, `bin`, `lib` Files for coding＆packages
* `/usr/local` ＝ “local” software
  - `/usr/local/bin`
  - `/usr/local/lib`
  - `/usr/local/man`
  - `/usr/local/sbin`
  - `/usr/local/share`
* `/usr/share` ＝ static data sharable across all architectures
  - `/usr/share/man` ＝ manual‑pages
### 📊 `/var` ＝ Variable data Files 🗂 expected to continuously change
* `/var/cache` ＝ applications’ cache data
* `/var/lib` ＝ data modified as programs run
* `/var/lock` ＝ lock Files to track resources in use
* `/var/log` ＝ log Files
* `/var/opt` ＝ Variable data for installed packages
* `/var/spool` ＝ tasks waiting to be processed
  - `/var/spool/cron`
  - `/var/spool/cups`
  - `/var/spool/mail`
* `/var/tmp` ＝ Temporary Files saved between reboots
> `/var` was originally given its name because its contents were deemed variable, in that they changed frequently. More recently, this is a bit of a misnomer because there’re many other directories that also contain data that changes frequently, particularly in the case of some of the core aforementioned virtual directories.
> 
> Nonetheless, `/var` still contains important things such as logs in the `/var/log` subdirectories… Logs are files that register events that happen on the system. If something fails in the kernel, it will be logged in a file in `/var/log`; if someone tries to break into your computer from outside, your firewall should also log that attempt. Additionally, `/var` also contains “spools” for tasks… These “tasks” could be jobs you send to a shared printer when you have to wait because another user is printing a long document, or mail that is waiting to be delivered to users on the system, etc.
---
> Depending on your Linux distro, your system might have some more major subdirectories hanging off of `/` as well, such as the `/snap` directory on an Ubuntu system because Ubuntu has recently incorporated “snap” packages as a means of distributing software. In that case, the `/snap` directory will contain all the Files＆software packages installed from snaps.
---

<h2 align="center">ℹ️ Why not store most personal files in <code>/usr</code> ❓</h2>

> The `/usr` directory was where users’ home directories were originally kept back in the early days of UNIX. However, `/home` has instead become the primary place where users should keep most personal files… These days, `/usr` typically contains a mish‑mash of directories which in turn likely contain applications, libraries, documentation, wallpapers, icons, or an assortment of other Files that may need to be shared by various applications or services…
> 
> You will also find `bin`, `sbin`, and `lib` directories within `/usr` though, but what is the difference between them versus their root‑hanging cousins? Well, arguably not much, nowadays. Originally, the `/bin` directory (hanging off of root) would only contain very basic commands such as `ls`, `mv`, or `rm`: i.e. the sorts of commands that would come pre‑installed in all UNIX／Linux installations as the bare minimum to run＆maintain a system, whereas `/usr/bin` would contain stuff users would personally choose to install＆run to use the system as a work‑station according to their preferences: such as word‑processors, web‑browsers, other applications, etc.
> 
> However, many modern Linux distributions increasingly just put everything into `/usr/bin` and then have `/bin` point to `/usr/bin` just in case erasing it completely would break something… So, while Debian, Ubuntu, and Mint still keep `/bin`＆`/usr/bin` (＋`/sbin`＆`/usr/sbin`) separate; other distros, like Arch or its derivatives, just have one “real” directory for binaries, `/usr/bin`, and the rest or `*bins` are “fake” directories that point to `/usr/bin`.