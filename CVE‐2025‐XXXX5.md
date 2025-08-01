**Issue affecting**: BC-FJA 2.1.0, BC-LTS 2.73.7

**Fixed versions**: BC-FJA 2.1.1, BC-LTS 2.73.8

**Platform affected**: All JVMs.

The use of a private instance class, rather than a private static class, in the AESNativeCBC class caused some garbage collectors to fail to collect native CBC ciphers when no longer in use. This could lead to OutOfMemoryError and subsequent failure of the calling application. The class has now been replaced with a private static class.