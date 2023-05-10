# IETF TEEP Working Group wiki page

## Introduction of TEEP

The TEEP is for vendors who develop products with a CPU or SoC that require secure updates of Software and Data.

* [Introduction, objective and use cases of TEEP](files/2023-IETF-TEEP-activity-2023-04-18-1.pdf)

Top page of the TEEP draft at IETF:
https://datatracker.ietf.org/wg/teep/about/

These are the key drafts:
* TEEP Architecture: https://datatracker.ietf.org/doc/draft-ietf-teep-architecture/
* TEEP over HTTP: https://datatracker.ietf.org/doc/draft-ietf-teep-otrp-over-http/
* TEEP Protocol: https://datatracker.ietf.org/doc/draft-ietf-teep-protocol/

## TA-Ref and TEEP-Device, one of the implementations of TEEP Protocol

The TEEP implementation is based on three drafts: the TEEP Architecture draft serves as the design basis, the TEEP Messages are transmitted over HTTP using the TEEP over HTTP draft, and the TEEP Protocol draft defines the format of the TEEP Messages.

It consists of two components: the TA-Ref and the TEEP-Device.

* ![Relationship of TA-Ref and TEEP-Device](files/TA-Ref_TEEP-Device-relationship-2.png)

1. Providing Docker images for setting up development environments.
2. All sources have copyright notices, license sentences, and SPDX identifiers on them, which is becoming increasingly important for the recent Software Supply Chain.
3. Providing Makefiles and build instructions.
4. Providing CI scripts (GitLab) that were used during development.
5. Providing all Git logs.

## [TA-Ref] Portable Programing Environment and API on Trusted Execution Environment (TEE)

The objective of TA-Ref is to provide an SDK that offers a portable programming environment for Intel SGX, ARM OP-TEE, and RISC-V Keystone.

It provides subsets of the Global Platform API along with tutorials and header files for programming.

The intention behind creating TA-Ref was to avoid the need for implementing initial assets from scratch on other CPUs. Instead, an abstraction layer was developed over SGX and RISC-V to enable running them all. These initial assets were originally developed on top of OP-TEE.

* [README documentation in pdf](files/ta-ref-open/ta-ref.pdf)

* [Tar file of README documentation in html](files/ta-ref-open/html_readme.tar.gz)

* [API documentation in pdf](files/ta-ref-open/ta-ref-spec.pdf)

* [Tar file of API documentation in html](files/ta-ref-open/html_spec.tar.gz)

* [Tar file of Source code](files/ta-ref-open/ta-ref_teep-master.tar.gz)


## [TEEP-Device] TEEP Protocol implementation on top of TA-Ref

The objective of the TEEP-Device was to confirm the protocol specification in the draft by attempting to implement it and identifying any issues and/or points to revise in order to improve perfection for the RFC.

Initially, it was developed to bring the implementation to the Hackathon of the IETF and test it for interoperability with other implementations.

The TEEP-Device confirms the TEEP Protocol specification by running it on all Intel SGX, ARM OP-TEE, and RISC-V Keystone.

* [README documentation in pdf](files/teep-device-open/teep-device.pdf)

* [Tar file of README documentation in html](files/teep-device-open/teep-device_readme_html.tar.gz)

* [Tar file of Source code](files/teep-device-open/teep-device-master.tar.gz)
