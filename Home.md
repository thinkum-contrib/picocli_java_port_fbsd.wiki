# picocli port (java/picocli) for FreeBSD Operating Systems - Notes

* **Synopsis:** [picocli](https://picocli.info/) provides an extensible API for command line processing in Java applications, in a manner reminiscent of GNU getopt

## Documentation

* [picocli Quick Guide](https://picocli.info/quick-guide.html)
* [picocli Manual](https://github.com/remkop/picocli/wiki/Manual-(3.0.0-SNAPSHOT))
* [Autocomplete for Java Command Line Applications](https://picocli.info/autocomplete.html)
* [API Docs](https://picocli.info/apidocs/) (NB: [picocli.CommandLine](https://picocli.info/apidocs/picocli/CommandLine.html))

## Case Study: Developing a CLI for application of ASF Velocity templates onto arbitary Data Publisher services

* NB: TL JOT - [RoboVM port (java/robovm) for FreeBSD Operating Systems - Notes](https://github.com/thinkum-contrib/robovm_java_port_fbsd/wiki) - Further Details:

    * Concept:  _Port Makefile templates_ library for FreeBSD ports; bundling with OSGi _metadata_ and _dependency resolution_ for JAR archives; bundle _distribution_ with Eclipse P2 repositories, for "Stand-alone" OSGi frameworks, and for IntelliJ

    * Concept of Application: "Typed Iterator" pattern - _Velocity templates_ application onto arbitrary _data publisher_ and _template source_ services

        * NB: DDS pub/sub model cf. OpenDDS (principally with regards to message-oriented data services. It may be a challenge to apply templates onto any continuous data stream services, alternately)

        * NB: [VFS commons](https://commons.apache.org/proper/commons-vfs/) - ASF

        * Host Filesystem as a Data Source (??)

        * Archive Filesystem as a Data Source (??)

        * General architectural concept: _Data Source_ Traversal, Tokenization, and Data Properties API for Velocity Templates (NB: Provenance Metadata as _Data Property_)

* picocli would be applied, in this case study, principally for processing of command line arguments to a "Template Application Tool"

## Case Study: Generating _autocompletion_ configuration for Java ports in FreeBSD

* ... may also be accomplished with application of a _shell tool_ in Java, using picocli

* TBD: Distribution of the synthesized _autocompletion_ code

## Tentative Case Study: CLI for Service Telemetry Management - JMX, OpenDMX - Servlet Applications and JOnAS 

* NB: OSGi in JOnAS; OSGi shell implementations cf. picocli subcommands
* TBD: Log Management for Java Service Applications, Site-Local Log Archiving Services

## Tentative Case Studies: CLI for Logic System Applications

### Tentative Case Study: CLI for PowerLOOM Applications in Java

(TBD)

### Tentative Case Study: CLI for Archival Provenance Data - EAD v3, PREMIS, MODS, and BibTeX Compat.

(TBD)
