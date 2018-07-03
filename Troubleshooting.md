# Troubleshooting

## Missing *.LSS Files on Linux

Due to the way Domino deals with case sensitivity on Linux, it's possible that LotusScript code importing *.lss files with capitalized names may fail to compile. The quickest fixes are:

- Modify the code to reference lowercase file names, which will work on Linux and Windows, or
- Create symlinks on the Linux server, e.g. `ln -s lsconst.lss LSCONST.LSS` et al

## Jar Dependencies From jvm/lib/ext

If your app expects that some Jars will be deployed to jvm/lib/ext and not included in a dependent plugin or in the NSF, currently the best way to handle that is to also deploy those jars to the compilation server. This is slated to be remedied in [Issue #54](https://github.com/OpenNTF/org.openntf.nsfodp/issues/54).