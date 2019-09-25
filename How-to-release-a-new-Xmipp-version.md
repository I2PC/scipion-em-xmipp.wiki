After freezing the `devel` branch and with all bugs fixed, we are able to release the changes contained in the `devel` branch. When all code seems right, **we must do a Pull Request** for each Xmipp repository from `devel` to `master`. **Once approved but not merged**, we can proceed with the release.

## Creating the Xmipp software bundle

*If the release only contain changes in the plugin (not in the rest of the Xmipp repositories), you can go to the next section below.*

Make sure that all is self-contained (keep in mind the rest of the Xmipp's repositories) and compatible with the current Scipion version. To do that, go for a fresh compilation as follow

(*We assume that the current version of Scipion is installed in `$scipionMASTER`.*)
```
cd
git clone https://github.com/I2PC/xmipp xmipp2release
cd xmipp2release

$scipionMASTER/scipion run ./xmipp all br=devel N=8

$scipionMASTER/scipion uninstallp -p scipion-em-xmipp
$scipionMASTER/scipion installp -p ~/xmipp2release/src/scipion-em-xmipp --devel --noBin

rm -rf $scipionMASTER/software/em/xmipp
ln -s ~/xmipp2release/build $scipionMASTER/software/em/xmipp

$scipionMASTER test --grep xmipp --run
```
If all goes well (no error should be in the tests, however we assume some ones... at least all those at [Buildbot](https://http://scipion-test.cnb.csic.es:9980/#/builders/52)) then, we can make the Xmipp bundle.

First ensures that the new version info is well set at the [Xmipp main script](https://github.com/I2PC/xmipp/blob/45c18d3397bcf94581b7568ed583729dfa1cab9f/xmipp#L40-L43). If not, update it, commit the change and push it.

Then, we are able to create the bundle
```
./xmipp tar Sources br=devel
```
A `xmippSrc-vX.YY.ZZ.tgz` should be crated, where `X.YY.ZZ` is according to the version info set above. To test it, move it to the Scipion's `software-em` directory and try to install it.
```
mv xmippSrc-vX.YY.ZZ.tgz $scipionMASTER/software/em/
rm -rf $scipionMASTER/software/em/xmipp   # just in case
$scipionMASTER/scipion installb xmippSrc-vX.YY.ZZ -j 8
$scipionMASTER/scipion test xmipp3.tests.test_protocols_xmipp_2d  # to check all is fine
```
If the installation doesn't work, make sure that [the version number in the plugin](https://github.com/I2PC/scipion-em-xmipp/blob/fa78fc12536b814275b9a1790e3570f69bf5f0fd/xmipp3/__init__.py#L41) match with the above one.

If all seems fine, the bundle `xmippSrc-vX.YY.ZZ.tgz` is ready to work with the plugin under `~/xmipp2release/src/scipion-em-xmipp`, thus upload the `.tgz` to Nolan to be able to get it remotely. If you don't know how to do it, please [ask Scipion's people](mailto:scipion@cnb.csic.es).


## Creating the PyPip module

First of all make sure that the [release information](https://github.com/I2PC/scipion-em-xmipp/blob/fa78fc12536b814275b9a1790e3570f69bf5f0fd/setup.py#L43) is updated and match with those above. Then, follow [this](https://scipion-em.github.io/docs/docs/developer/creating-a-plugin#create-and-upload-distribution), which basically is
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
./xmipp git tag 'vX.YY.ZZ-GreekGod'
./xmipp git push origin 'vX.YY.ZZ-GreekGod'
```

Finally, **merge the Pull Requests at the 4 repositories** to conclude the release!