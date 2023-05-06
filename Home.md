# IETF TEEP Working Group wiki page

## Introduction of TEEP

The TEEP is for Vendors who develop products with CPU or SoC require Secure Update of software and data.

* [Introduction, objective and use cases of TEEP](files/2023-IETF-TEEP-activity-2023-04-18-1.pdf)

## TA-Ref and TEEP-Device, one of the implementations of TEEP Protocol

* ![Relationship of TA-Ref and TEEP-Device](files/TA-Ref_TEEP-Device-relationship-1.png)

1. Providing docker image for setting up development environments.
2. All the sources having copyright notice, license sentences and SPDX identifier on them, which is getting important for recent Software Supply Chain.
3. Providing Makefile and build instructions.
4. Providing CI scripts (gitlab) what was used during the development.
5. Providing all git log.

## [TA-ref] Portable Programing Environment and API on Trusted Execution Environment (TEE)

The objective of TA-Ref is an SDK to provide a portable programming environment on Intel SGX, ARM OP-TEE and RISC-V Keystone.

It provides subsets of Global Platform API with tutorials and header files for programming.

The intention of creating the TA-Ref was that initial assets were all developed on top of OP-TEE and preferred avoiding to implement them from scratch on other CPUs by having an abstraction layer over SGX and RISC-V to run them all.

* [README documentation in pdf](files/ta-ref-open/ta-ref.pdf)

* [Tar file of README documentation in html](files/ta-ref-open/html_readme.tar.gz)

* [API documentation in pdf](files/ta-ref-open/ta-ref-spec.pdf)

* [Tar file of API documentation in html](files/ta-ref-open/html_spec.tar.gz)

* [Tar file of Source code](files/ta-ref-open/ta-ref_teep-master.tar.gz)


## [TEEP-device] TEEP Protocol implementation on top of ta-ref

The objective of TEEP-device was to confirm the protocol specification in the draft by trying to implement it and to find issues and/or points to revise to improve perfection for the RFC.

Initially it was developed for bringing the implementation at the Hacakthon of the IETF and try it for interoperability with other implementations.

The TEEP-device confirms the TEEP Protocol specification by running it on all Intel SGX, ARM OP-TEE and RISC-V Keystone. 

* [README documentation in pdf](files/teep-device-open/teep-device.pdf)

* [Tar file of README documentation in html](files/teep-device-open/teep-device_readme_html.tar.gz)

* [Tar file of Source code](files/teep-device-open/teep-device-master.tar.gz)
