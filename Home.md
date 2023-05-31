# IETF Trusted Execution Environment Provisioning (TEEP) Protocol Wiki Page

## Introduction

To simplify the life of developers interacting with Trusted Applications in a Trusted Execution Environment (TEE), an interoperable protocol for managing TAs running in different TEEs of various devices is needed - the TEEP protocol.

TEEP is the first protocol draft to adopt Concise Binary Object Representation (CBOR).
Suitable for constrained devices and IoT while keeping similarity of JSON.

[Introduction, objective and use cases of TEEP](files/2023-IETF-TEEP-activity-2023-04-18-1.pdf)

The charter page of the TEEP working group can be found at:
https://datatracker.ietf.org/wg/teep/about/

These are the main working group documents:

* TEEP Architecture: https://datatracker.ietf.org/doc/draft-ietf-teep-architecture/
* TEEP over HTTP: https://datatracker.ietf.org/doc/draft-ietf-teep-otrp-over-http/
* TEEP Protocol: https://datatracker.ietf.org/doc/draft-ietf-teep-protocol/

## Implementations

This section describes one of the TEEP protocol implementations.

This implementation is based on three drafts: 

- The TEEP architecture draft serves as the design foundation.
- TEEP messages are transmitted over HTTP, as described in the TEEP over HTTP draft.
- The TEEP protocol draft defines the format of the TEEP messages.

The implementation consists of two components: the TA-Ref and the TEEP-Device

![Relationship between TA-Ref and TEEP-Device](files/TA-Ref_TEEP-Device-relationship-2.png)

1. Providing Docker images for setting up development environments.
2. All sources have copyright notices, license statements, and SPDX identifiers, which are becoming increasingly important for the software supply chain purposes.
3. Providing Makefiles and build instructions.
4. Providing CI scripts (GitLab) that were used during development.
5. Providing all Git logs.

## [TA-Ref] Portable Programming Environment and API on Trusted Execution Environment (TEE)

The objective of the TA-Ref component is to provide an SDK that offers a portable programming environment for Intel SGX, ARM OP-TEE, and RISC-V Keystone.

It provides a subset of the Global Platform API along with tutorials and header files for programming.

The intention behind creating TA-Ref was to avoid the need for implementing initial assets from scratch on other CPUs. Instead, an abstraction layer for SGX and RISC-V was developed. These initial assets were originally developed on top of OP-TEE.

* [README documentation in pdf](files/ta-ref-open/ta-ref.pdf)

* [Tar file of README documentation in html](files/ta-ref-open/html_readme.tar.gz)

* [API documentation in pdf](files/ta-ref-open/ta-ref-spec.pdf)

* [Tar file of API documentation in html](files/ta-ref-open/html_spec.tar.gz)

* [Repo on github](https://github.com/mcd500/ta-ref)

* [Tar file of Source code](files/ta-ref-open/ta-ref_teep-master.tar.gz)


## [TEEP-Device] TEEP Protocol Implementation on Top of TA-Ref

The objective of the TEEP-Device component was to validate the protocol specification and to identify any issues. This helped to improve the quality of the IETF specification.

Initially, the implementation was used in the IETF hackathon events and used for interoperability testing against other implementations.

The TEEP-Device confirms the TEEP Protocol specification by running it on Intel SGX, ARM OP-TEE, and RISC-V Keystone.

* [README documentation in pdf](files/teep-device-open/teep-device.pdf)

* [Tar file of README documentation in html](files/teep-device-open/teep-device_readme_html.tar.gz)

* [Repo on github](https://github.com/mcd500/teep-device)

* [Tar file of Source code](files/teep-device-open/teep-device-master.tar.gz)
