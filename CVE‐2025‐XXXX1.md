**Issue affecting**: BC Java 1.77

**Fixed versions**: BC Java 1.78

**Platform affected**: All JVMs.

Creation of ASN.1 OIDs from encodings was uncapped, other than the maximum size of an ASN1Object. While, strictly speaking this is valid, it could be used for a DOS attack. In following the practice of other providers we have adopted a limit of 4096 bytes on the size of an encoded identifier and a cap of 16385 characters on an identifier string.