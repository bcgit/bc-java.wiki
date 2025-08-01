**Issue affecting**: BC Java 1.78

**Fixed versions**: BC Java 1.79

**Platform affected**: All JVMs.

PKIXCertPathReviewer did not have an established limit on the size of the name constraints object. Where the class was in use this lack of a limit could be used to provide the source of a DOS attack.