# Why did MacOS develop its own package manager?
* Keg only installation vs system installation (so that it doesn't overlay system tools)
* Brew wanted to use ruby because it was already part of MacOS
* They wanted contributions from the community - It uses github for everything, including formulae

# Pros and Cons of z/OS having its own package manager

# DNF5
* **EDIT:** [dnf5 has landed in Fedora 41](https://fedoramagazine.org/announcing-fedora-linux-41/)
* built around [rpm](https://rpm.org/)
* (traditionally) required root privs and affects system libraries - could affect pre-installed software

**Links for reference:**  
Owners are RedHat employees - [https://fedoraproject.org/wiki/Changes/SwitchToDnf5#Owner](https://urldefense.proofpoint.com/v2/url?u=https-3A__fedoraproject.org_wiki_Changes_SwitchToDnf5-23Owner&d=DwQGaQ&c=BSDicqBQBDjDI9RkVyTcHQ&r=Pe7QZxTbgnRtHaB-2ajgMSXoQkwQo7m-SdeisqlNbq4&m=ywzuy1KHE7c6ypMckS6py8YkehU_5jAC4falP9g7QlQACjOZemh6ZDsnjaDeZDSc&s=Kg2bgWPcGZF7vJ32jmyt4oyNFjmd7MRDL8i0xov17s4&e=)  
Announcement & discussion thread - [https://fedoraproject.org/wiki/Changes/SwitchToDnf5#Current_status](https://urldefense.proofpoint.com/v2/url?u=https-3A__fedoraproject.org_wiki_Changes_SwitchToDnf5-23Current-5Fstatus&d=DwQGaQ&c=BSDicqBQBDjDI9RkVyTcHQ&r=Pe7QZxTbgnRtHaB-2ajgMSXoQkwQo7m-SdeisqlNbq4&m=ywzuy1KHE7c6ypMckS6py8YkehU_5jAC4falP9g7QlQACjOZemh6ZDsnjaDeZDSc&s=7U3rBPCLrJYBVIXM0KLvXzN6fHamlzuA5qbbGSOSRVQ&e=)  
readthedocs - [https://dnf5.readthedocs.io/en/latest/index.html](https://urldefense.proofpoint.com/v2/url?u=https-3A__dnf5.readthedocs.io_en_latest_index.html&d=DwQGaQ&c=BSDicqBQBDjDI9RkVyTcHQ&r=Pe7QZxTbgnRtHaB-2ajgMSXoQkwQo7m-SdeisqlNbq4&m=ywzuy1KHE7c6ypMckS6py8YkehU_5jAC4falP9g7QlQACjOZemh6ZDsnjaDeZDSc&s=4I4RwOGsK5ykf5op_Sw2fcYgg35LZDTo3x8YhxVteGQ&e=)

**First step may be to port rpm** - [https://github.com/rpm-software-management/rpm](https://urldefense.proofpoint.com/v2/url?u=https-3A__github.com_rpm-2Dsoftware-2Dmanagement_rpm&d=DwMGaQ&c=BSDicqBQBDjDI9RkVyTcHQ&r=Pe7QZxTbgnRtHaB-2ajgMSXoQkwQo7m-SdeisqlNbq4&m=ywzuy1KHE7c6ypMckS6py8YkehU_5jAC4falP9g7QlQACjOZemh6ZDsnjaDeZDSc&s=_FRPQoD23c_jZp_n9u993rgPpd1R4fY75LpawJkfIOw&e=)  
rpm​ probably needed to allow offline installs from .rpm​ files  
dnf5 is higher level - [https://github.com/rpm-software-management/dnf5](https://urldefense.proofpoint.com/v2/url?u=https-3A__github.com_rpm-2Dsoftware-2Dmanagement_dnf5&d=DwMGaQ&c=BSDicqBQBDjDI9RkVyTcHQ&r=Pe7QZxTbgnRtHaB-2ajgMSXoQkwQo7m-SdeisqlNbq4&m=ywzuy1KHE7c6ypMckS6py8YkehU_5jAC4falP9g7QlQACjOZemh6ZDsnjaDeZDSc&s=_Tcnz6h8-KwHmv3cr_hQGBLBQmDPuguyuINBMDgbnoQ&e=)

**On root/elevation:**  
Because we're porting, we can swap the code that checks if the command is being run as uid 0, to make it check for some other pre-determined uid/gid instead.  
At the zOS level, we can decide that uid:gid 9991:9999 is a special combo, and is to be used on the RACF user/group which we want to consider `sudo`.  
Then, with a combo of sudoers and RACF groups, and general RACF profiles/classes, we should be able to figure something out... like some route to elevated access.

Because we have overlayfs now, another option is to write into overlays instead.  
We can't do exactly what's described below, but can use it for inspiration -   
https://docs.fedoraproject.org/en-US/bootc/dnf/#_using_dnf_at_runtime  
https://www.freedesktop.org/software/systemd/man/latest/systemd-sysext.html

**On datasets:**  
Feeling confident that the combo of [libdio](https://github.com/zopencommunity/libdio)/[asmdio](https://github.com/MikeFultonDev/asmdio) is sufficient to allow rpm/dnf5 to write/install into datasets.  
This means *dio either needs to go into upstream rpm/dnf, or we simply add it as a pre-req to rpm/dnf and eventually make it a part of OEF.


**Advantages:**
* Relies on decades of development & improvements
* spec language is improving constantly
* --installroot​ can be used to install in non-system locations
* Dependency mgmt
* group install
* allows wider adoption of zopen via repo mgrs' existing support for yum/dnf
* can add plugins
* RedHat skills are available within IBM now
* Switch to industry standard naming:
  * 31-bit - `zstd-1.5.5-4.zos24.s390.{pax.zst,pax.Z,rpm}​`
  * 64-bit - `zstd-1.5.5-4.zos24.s390x.{pax.zst,pax.Z,rpm}​`

**Disadvantages:**
* May not be a quick task
* Need to refactor zopen (meta) to limit its scope to being a build tool

