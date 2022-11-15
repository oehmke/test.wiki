### ESMF_8_5_0_beta_snapshot_04

* Commits: 4737c37db054be2ebd35b658838ed0a1080f2cca, 795dd0f53a4943fe519307e92ad328a9ee714995, d2d5eeec87d848f42f76a2ebf17a27c49b85dd04, eea04dbb9587ae731d7daf4fafdbed535125de7b, a68655dea0cff3f4de01e08e1f1b6c35595cd4ef
  * Reason for change: This commit changes the cubed sphere coordinate generation to use R8 reals. This makes the algorithm more accurate and also aligns it better with the same algorithm used by NASA. 
  * Expected bit-for-bit changes:
    * Small changes to the coordinate values produced by ESMF_GridCreateCubedSphere() or ESMF_MeshCreateCubedSphere(), and also changes to anything which depends on those values (e.g. regridding weights). 

### ESMF_8_5_0_beta_snapshot_03