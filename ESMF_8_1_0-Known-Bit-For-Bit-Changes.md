This page describes the known or expected bit-for-bit changes between ESMF_8_1_0 beta snapshots. If there is no entry between snapshots, then there are no known bit-for-bit changes between them. However, given the finite nature of testing and human understanding, it's possible that there are changes that we haven't discovered yet. As new ones are discovered we will continue to add them (even between older snapshots). 

The bit-for-bit changes covered here do not include those caused by aggressive compiler optimizations. For example, our current bit-for-bit testing is done using flags that limit compiler optimizations to those that don't change answers (e.g. "-fp-model precise" on Intel compilers). 

### ESMF_8_1_0_beta_snapshot_08
  * Commit: d28a0ddec035ea81c8ca29576d767ebf6968e1a7
    * Reason for change: This commit fixes a problem that could result in erroneously unmapped destinations when going from a very fine source grid to a coarse destination grid (e.g. 1/20 degree to 10x15 degree).
    * Expected bit-for-bit changes:
      * ESMF_REGRIDMETHOD_CONSERVE_2ND: roundoff level changes in weight values because of a change in the order of calculation.
      * All regrid methods: Missing weights being added for very fine source grid to coarse destination grid regridding cases as this fix comes into play. 

### ESMF_8_1_0_beta_snapshot_07

### ESMF_8_1_0_beta_snapshot_06

### ESMF_8_1_0_beta_snapshot_05

### ESMF_8_1_0_beta_snapshot_04

### ESMF_8_1_0_beta_snapshot_03

### ESMF_8_1_0_beta_snapshot_02

### ESMF_8_1_0_beta_snapshot_01

### ESMF_8_0_0