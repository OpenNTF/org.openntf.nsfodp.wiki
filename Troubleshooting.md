# Troubleshooting

## Missing *.LSS Files on Linux

Due to the way Domino deals with case sensitivity on Linux, it's possible that LotusScript code importing *.lss files with capitalized names may fail to compile. The quickest fixes are:

- Modify the code to reference lowercase file names, which will work on Linux and Windows, or
- Create symlinks on the Linux server, e.g. `ln -s lsconst.lss LSCONST.LSS` et al