## SPI considerations

  * how to determine which classes / sources are tests?
    * mvn-surefire can pass patterns for inclusion/exclusion (as it's how it works anyway) 
  * we will need factories for SPI implementations relying on what the caller has available, e.g. git will need hashes of previous checkout and current head