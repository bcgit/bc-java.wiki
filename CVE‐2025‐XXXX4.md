**Issue affecting**: BC Java 2.1.0

**Fixed versions**: BC Java 2.1.1

**Platform affected**: All JVMs.

The JCE Cipher.doFinal() which takes input and output arrays can accidentally overwrite input where the two arrays are the same and the output is offset to a different value from the input offset leading to the production of garbage encryptions/decrytions.