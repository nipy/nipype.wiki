Instructions from release 0.14:
1. `git pull`
2. `make specs`
3. uncommitted files?
4. clean the source tree
   * git clean -f -d --dry-run
   * git clean -f -d
5. Modify `CHANGES` (replace "Next release" with release number and date)
  - make sure to point to milestone page for all PRs
  - update `.mailmap` 
```
git log --pretty="%aN <%aE> %an <%ae>" | sort | grep -v 'noreply@github.com' | uniq > .mailmap
```
  - arrange `.zenodo.json` by additions
6. Modify `nipype/info.py` and `doc/conf.py` with new release number (remove ".dev")
7. Add previous release to `doc/documentation.rst`
8. update [conda build](https://github.com/conda-forge/nipype-feedstock)
    * update `recipe/meta.yaml`
    * test conda build!!
9. annotated tag, commit, and push
10. upload to PyPi (`make upload_to_pypi`)
    - remove travis deploy which breaks wheel
    - upload to pypi locally using twine (both sdist and bdist)
11. Change `nipype/info.py` to .dev and add a new header "Upcoming Release" to `CHANGES`
12. Commit and push

---OUTDATED??---

1. git pull
2. make specs
3. check if there is anything uncommitted
4. clean the source tree 
    * git clean -f -d --dry-run
    * git clean -f -d
5. run all tests
6. Modify CHANGES page - replace "Next release" with release number and date
7. Modify info.py with new release number - make sure to remove ".dev" from _version_extra
8. Change version number in doc/_templates/sidebar_versions.rst
9. Change version number in doc/users/install.rst
10. Remove add previous release to doc/documentation.rst
11. Build docs and make sure everything looks good
12. SSH to sourceforge 
    * ssh gorgolewski,nipy@shell.sourceforge.net create
    * ssh gorgolewski@shell.sourceforge.net
13. Copy old docs for archiving:
    * cd /home/project-web/nipy/htdocs/nipype
    * mkdir <old_version>
    * cp -ar [^0-9]* <old_version>
14. Upload new documentation
    * cd doc
    * make sf_filo
15. Commit, tag, push
16. Upload to pypi
    * make upload_to_pypi
17. Change info.py to .dev and add a new header in changelog
18. Commit and push