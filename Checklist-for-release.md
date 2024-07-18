Checklist for release
=====================

Many of these things will only work on Helen's computer.

# General

- alter version.h so that correct features are enabled
- make sure no stray automatic PDBs are created
- make sure sandbox is missing
- check issues for any outstanding issues which must be completed before release
- ensure contents of local shared data match the assets in the repository 
- commit all code to the working branch
- choose new version tag.
- establish a change log from commits for this tag.
- update meson.build to make note of the new version tag.
  * check Mac OS X app.
  * check web application.
  * check Linux application.
When happy,
- update master branch to last commit
- choose the new version tag and mark the commit.
- Mailing list announcement

# Mac OS X

- copy in new vagabond.gui to Rope.app in Applications
- run fixit.sh
- Have you introduced any new libraries or updated others? If so,
* Copy libraries over
* Edit fixit.h to include the install_name_tool entry for that library
* check new libraries for additional dependencies and fix if needed
* copy in any new assets into Resources _and make sure shaders_450 becomes shaders_
- run ~/package_rope.sh, which will
	* removes list of existing projects
	* zips up current version into Rope.app.zip
- test local install
- check recent images
- check recent shaders
- check missing features are genuinely missing
- if satisfied, rename Rope.app.zip to Rope_{tag}_YYYY_MM_DD.app.zip
- upload the renamed zip file to
- When ready,
* add link to install.php on local ~/Sites/rope_website
* upload install.php to

# Web version

- make sure assets are up to date
- check correct optimisation level for compile and link
- cd build/website; ./refresh.sh to update assets directory
- compile version for web (:W)
- test the web version at localhost
- check recent images
- check recent shaders
- check missing features are genuinely missing
- If satisfied, go to lynx:www/rope.hginn.co.uk/web and copy index.* files into an archive_YYYY_MM_DD directory.
- Upload the new web app to

# Linux version

- log onto
- Go to ~/flatpak/
- If you’re compiling the final version, check rope.yaml for `--buildtype=release`
- If you’re compiling a test version, make sure it is pointing to the right branch, tag if not
- make sure any new libraries are up to date in rope.yaml and corresponding json in shared-libs
- go to /tmp and delete rope_build
- `flatpak-builder -v --force-clean rope_build ~/flatpak/rope.yaml #buildme`
- (If this fails you may need to delete .flatpak_builder altogether)
- `sudo flatpak-builder --repo=rope.repo --force-clean rope_build ~/flatpak/rope.yaml #repome`
- `sudo flatpak build-bundle rope.repo rope.flatpak uk.co.hginn.rope #bundleme`
- Check install: `sudo flatpak install rope.flatpak #installme`; 
- and test version (needs GUI) using `flatpak run uk.co.hginn.rope`;
- in the case of needing to debug, ignore other online instructions.
  * in order to export Debug symbols, skip the repo stage.
  * modify `rope.yaml` to compile `--buildtype=debug`.
  * firstly uninstall existing rope: `sudo flatpak uninstall uk.co.hginn.rope`
  * Run `sudo flatpak-builder --force-clean --install rope_build ~/flatpak/rope.yaml` to directly install
  * Open flatpak in development: `flatpak-builder --run rope_build ~/flatpak/rope.yaml sh`
- Rename rope.flatpak to include the version number
- update install.php to change the two instances of the version number in the Ubuntu section.
- Upload the fixed install.php and flatpak to