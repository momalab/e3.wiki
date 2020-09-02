## Encrypt Everything Everywhere (E3)

E<sup>3</sup> (Encrypt-Everything-Everywhere) is an easy-to-use open-source homomorphic encryption framework developed by the MoMA Lab at New York University Abu Dhabi. The framework provides C++ classes for supporting computation on private data. E<sup>3</sup> is usability-oriented, allowing programmers to incorporate privacy to their programs without expertise in cryptography.

In its first version, E<sup>3</sup> encrypts variables using Fully Homomorphic Encryption and provides a rich set of C++ operators to the programmer.

To get started, take a look at the [Introduction](https://github.com/momalab/e3test/wiki/Introduction) section to learn more about the framework.

If you use our framework, please cite our paper titled "E<sup>3</sup>: A Framework for Compiling C++ Programs with Encrypted Operands", which can be found here: https://eprint.iacr.org/2018/1013. The paper describes the process of using E<sup>3</sup>, as well as how to add new libraries to the framework.

Current state: July 2020

## Table of Contents
* [Introduction](https://github.com/momalab/e3test/wiki/Introduction)
  *  [Homomorphic Encryption](https://github.com/momalab/e3test/wiki/Introduction#homomorphic-encryption)
  *  [E3 Framework](https://github.com/momalab/e3test/wiki/Introduction#e3-framework)
     *  [Scenario and Parties](https://github.com/momalab/e3test/wiki/Introduction#scenario-and-parties)
     *  [E3 Elements](https://github.com/momalab/e3test/wiki/Introduction#e3-elements)
     *  [Supported FHE Libraries](https://github.com/momalab/e3test/wiki/Introduction#ssupported-fhe-libraries)
     *  [Bridging](https://github.com/momalab/e3test/wiki/Introduction#bridging)
* [Installing E3](https://github.com/momalab/e3test/wiki/Installing-E3)
  * [E3 Dependencies](https://github.com/momalab/e3test/wiki/installing-e3#e3-dependencies)
  * [Setting Up E3 in Windows](https://github.com/momalab/e3test/wiki/installing-e3#setting-up-e3-in-windows)
     * [Setting Up Environment Variables](https://github.com/momalab/e3test/wiki/installing-e3#setting-up-environment-variables)
     * [Setting up Microsoft Compiler](https://github.com/momalab/e3test/wiki/installing-e3#setting-up-microsoft-compiler)
     * [Setting up Cygwin](https://github.com/momalab/e3test/wiki/installing-e3#setting-up-cygwin)
  * [Building E3 (Linux and Windows)](https://github.com/momalab/e3test/wiki/installing-e3#building-e3-linux-and-windows)
  * [Installing External Encryption Libraries](https://github.com/momalab/e3test/wiki/installing-e3#installing-external-encryption-libraries)
* [Using E3 in Your Program](https://github.com/momalab/e3test/wiki/Using-E3-in-Your-Program)
  * [CPP File](https://github.com/momalab/e3test/wiki/Using-E3-in-Your-Program#cpp-file)
  * [Configuration File](https://github.com/momalab/e3test/wiki/Using-E3-in-Your-Program#configuration-file)
* [Building Your Program With E3](https://github.com/momalab/e3test/wiki/Building-Your-Program-with-E3)
  * [Bob and Alice](https://github.com/momalab/e3test/wiki/Building-Your-Program-with-E3#bob-and-alice)
  * [Automatic Building](https://github.com/momalab/e3test/wiki/Building-Your-Program-with-E3#automatic-building)
  * [Manual Building](https://github.com/momalab/e3test/wiki/Building-Your-Program-with-E3#manual-building)
* [Implementing Special Operations in E3](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-E3)
  * [Batching](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#batching)
  * [Bridging](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#bridging)
  * [Ciphertext-Plaintext Operations](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#ciphertext-plaintext-operations)