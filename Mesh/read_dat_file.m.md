
`read_dat_file` imports text and mixed text/binary files following a certain internal format. This is included here because it is used to read `splines.dat` files as a matlab-based alternative to MDF .xml fascicle storage. This function may be depriciated and can be factored away. 

The goal was to enable straightforward Matlab/Python/etc interoperability & lightweight data exchange for large datasets. 


As of v0.3, the following files are supported: 
- (text-only) *.titr.dat     *.im_pot.dat  
- (binary)    *.ve.dat       *.splines.dat

Other files can be handled with a minumum of complaining, provided they 
 consist of the following: `BEGIN [data_object] { ... `

