To release a new flowgrind version the following steps should be taken:

## Source code
* Update configure.ac with the new version number
* Update ./NEWS file with [milestone description from Github](https://github.com/flowgrind/flowgrind/issues/milestones)
* Update ./debian/changelog according with the same description
* Create a new tag

        git commit -a -m "prepare flowgrind-X.X.X"
        git tag -s -m "tag flowgrind-X.X.X" flowgrind-X.X.X `git rev-parse HEAD`
        git push origin flowgrind-X.X.X

* Make release and create tarball

        ./scripts/make-release.sh X.X.X

* Update doxgen documentation

        doxygen Doxyfile
        git checkout -b gh-pages upstream/gh-pages
        rm -r ./doxygen/*
        cp -r ./doc/html/* ./doxygen
        git add ./doxygen
        git commit -a -m "update doxygen documentation for flowgrind-X.X.X"

* Update Coverity Scan

        git checkout -b coverity_scan upstream/coverity_scan
        git merge upstream/master
        git commit -a -m "update coverity scan for flowgrind-X.X.X"

## Github
* Close milestone flowgrind-X.X.X
* Create release from new (existing) tag with milestone description as release note
* Add tarball, signature and MD5 hash to release

## Ubuntu PPA
* Download the newly created tarball

        tar xfj flowgrind-*.tar.bz2
        cd flowgrind-*
        vi debian/changelog (e.g. unstable -> lucid)
* Build Debian package and upload it to the PPA

        debuild -S -sa
        cd ..
        dput ppa:umic-mesh/flowgrind  flowgrind_*.changes