Let's assume that we want to make a new Xmipp version from the 'devel' branch with a version name **X.YY.ZZ** where **X=3** (to keep the main version number to be able to sort the version as usual. Also to keep the name *xmipp3*), **YY=Year** of the release, **ZZ=Month** of release. Also, we name the version following Greek gods ([Apollo, Boreas...](https://greekgodsandgoddesses.net/gods/)), see the [TAGging section below](https://github.com/I2PC/scipion-em-xmipp/wiki/How-to-release-a-new-Xmipp-version#making-a-git-tag-and-promoting-the-code-to-master).

## Make release branches
Create a branch where freeze the code and fix some minor bug before to upgrade the version for all Xmipp repositories. The usual name for that branch is `release-X.YY.ZZ`.

 > If some Xmipp repository has not to be uploaded (scipion-em-xmipp, xmipp, xmippViz, xmippCore), please make this `release-X.YY.ZZ` branch from the `master` one in order to make sure that the update from other repos is compatible. In this way, we will also be able to include some bug fixing during the release procedure.

### Set the version to the code
There are three types of version tags. One is the plugin version (in sync with pypi), other is the software version (related with the name of the tgz hosted in the Scipion web) and, finally, the third is the linking from the plugin to the software.

 * **Pypi version**: It must be set at `$XMIPP_BUNDLE/src/scipion-em-xmipp/setup.py` --> [setup( ... version=YY.ZZ ...)](https://github.com/I2PC/scipion-em-xmipp/blob/c12a1115f268ec77edd34bf5c84e6ffad256a818/setup.py#L43). This must be sync with [the pypi versions](https://pypi.org/project/scipion-em-xmipp/#history) since this version is used when the pypi module is created and uploaded.
 * **Software version**: It must be set at `$XMIPP_BUNDLE/src/xmipp/xmipp` --> [XMIPP_VERSION=X.YY.ZZ](https://github.com/I2PC/xmipp/blob/f152af31ff8ab6400b77c7fb513aa3319901b3a3/xmipp#L41). This version is used when the software is compiled and the `xmipp_version` is done, to create the end-of-installation token (`$XMIPP_HOME/vX.YY.ZZ`) and when the bundle is created using `./xmipp tar ...` with an automatic version.
 * **Linking version**:It must be set at `$XMIPP_BUNDLE/src/scipion-em-xmipp/xmipp3/__init__.py` --> [_currentVersion = 'X.YY.ZZ'](https://github.com/I2PC/scipion-em-xmipp/blob/c12a1115f268ec77edd34bf5c84e6ffad256a818/xmipp3/__init__.py#L41). This is used to find the binaries to install.


## Creating the Xmipp software bundle

When the `release-X.YY.ZZ` branch is ready and all bugs seem fixed, **we must do a Pull Request** for each Xmipp repository from `release-X.YY.ZZ` to `master`. Once approved but **not merged yet**, we can start with the release procedure.

*If the release only contain changes in the plugin (not in the rest of the Xmipp repositories), you can go to the next section below.*

Make sure that all is self-contained (keep in mind the rest of the Xmipp's repositories) and compatible with the current Scipion version. To do that, go for a fresh compilation as follow

(*We assume that the current version of Scipion is installed in `$scipionMASTER`.*)
```
cd
git clone https://github.com/I2PC/xmipp xmipp2release
cd xmipp2release

$scipionMASTER/scipion run ./xmipp all br=release-X.YY.ZZ N=8

$scipionMASTER/scipion uninstallp -p scipion-em-xmipp
$scipionMASTER/scipion installp -p ~/xmipp2release/src/scipion-em-xmipp --devel

rm -rf $scipionMASTER/software/em/xmipp
ln -s ~/xmipp2release/build $scipionMASTER/software/em/xmipp

$scipionMASTER test --grep xmipp --run
```
If all goes well (no error should be in the tests, however we assume some ones... at least all those at [Buildbot](https://http://scipion-test.cnb.csic.es:9980/#/builders/52)) then, we can make the Xmipp bundle.

First ensures that the new version info is well set at the [Xmipp main script](https://github.com/I2PC/xmipp/blob/45c18d3397bcf94581b7568ed583729dfa1cab9f/xmipp#L40-L43). If not, update it, commit the change and push it. **All should be pushed to github since the bundle is done from the github/branch, instead of you local version.**

Then, we are able to create the bundle
```
./xmipp tar Sources br=release-X.YY.ZZ
```
A `xmippSrc-vX.YY.ZZ.tgz` should be crated, where `X.YY.ZZ` is according to the version info set above. To test it, move it to the Scipion's `software-em` directory and try to install it.
```
mv xmippSrc-vX.YY.ZZ.tgz $scipionMASTER/software/em/
rm -rf $scipionMASTER/software/em/xmipp   # just in case
$scipionMASTER/scipion installb xmippSrc-vX.YY.ZZ -j 8
$scipionMASTER/scipion test xmipp3.tests.test_protocols_xmipp_2d  # to check if all is fine
```
If the installation doesn't work, make sure that [the version number in the plugin](https://github.com/I2PC/scipion-em-xmipp/blob/fa78fc12536b814275b9a1790e3570f69bf5f0fd/xmipp3/__init__.py#L41) match with the above one.

If all seems fine means that bundle `xmippSrc-vX.YY.ZZ.tgz` is compatible to work with the Scipion under `$scipionMASTER` and under the plugin at `~/xmipp2release/src/scipion-em-xmipp`, thus upload the `.tgz` to Nolan to be able to get it remotely. If you don't know how to do it, please [ask Scipion's people](mailto:scipion@cnb.csic.es).


## Creating the PyPi module

**First of all make sure** that the [release information](https://github.com/I2PC/scipion-em-xmipp/blob/fa78fc12536b814275b9a1790e3570f69bf5f0fd/setup.py#L43) is updated and match with those above.

Then, follow [this](https://scipion-em.github.io/docs/docs/developer/creating-a-plugin#create-and-upload-distribution), which basically is
```
cd src/scipion-em-xmipp
rm -rf dist/*    # To clean the already uploaded modules
python setup.py sdist
twine upload dist/* -c "scipion-2.0"
```
after `-c` flag must be the lowest Scipion's compatible version.


## Making a git-TAG and promoting the code to MASTER

After concluding the two section above, the new Xmipp version is already released. Congrats! Publish it in mailing list, Twitter... but also we want to keep this checkpoint in the git history by a TAG and we must promote the code to the master branch.

```
cd ~/xmipp2release
./xmipp git tag 'vX.YY.ZZ-GreekGod'   # replace GreekGod for one in the list below
./xmipp git push origin 'vX.YY.ZZ-GreekGod'
```
we name the version following Greek gods ([Apollo, Boreas...](https://greekgodsandgoddesses.net/gods/))

Finally, **merge the Pull Requests at the 4 repositories** to conclude the release!

## Final considerations
Probably, you want all the bug fixings during the release also in the `devel` branch.

To do so, **make a Pull Request from `release-X.MM.YY` to `devel`**.

Once all code is migrated to `master` and `devel`, we are able to delete the branch.