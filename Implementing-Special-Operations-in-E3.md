
E3 supports multiple cryptographic operations that can be used within your secure program. On this page, three of these will be discussed along with short examples that demonstrate how each one can be used. 

These operations include:
* [Batching](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#batching)
* [Bridging](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#bridging)
* [Ciphertext-Plaintext Operations](https://github.com/momalab/e3test/wiki/implementing-special-operations-in-e3#ciphertext-plaintext-operations)

## Batching
In FHE, batching is the process of packing multiple plaintexts into one ciphertext. Therefore, if one homomorphic operation is performed on this ciphertext, it will simultaneously be performed on all of the plaintexts packed in the ciphertext. This instruction is called Single Instruction, Multiple Data (SIMD), as it allows parallel execution of an operation on multiple plaintexts.

In E3, only the SEAL library supports batching. Therefore, when using batching, it is important to use this library as the underlying encryption scheme. In the configuration file, you must also set the "encoder" parameter to be "batch". 

To pack multiple plaintexts into a single ciphertext, the plaintexts must be connected by underscores and followed by the postfix after the last plaintext. For example:
```
_5_7_9_1_2_4_Ea
```
Packed ciphertexts are declared using the same secure types as regular integers (SecureInt, SecureUint...). Note that the number of slots available in a ciphertext is a very large number that is equal to the polynomial modulus degree (see [Configuration File](https://github.com/momalab/e3test/wiki/Using-E3-in-Your-Program#configuration-file)). Therefore, when a ciphertext is packed like the example above, not all the slots will be used. In E<sup>3</sup>, the rest of the empty slots in the ciphertext will be filled with the last value in the constant. In the example above, the value 4 will be repeated in the ciphertext until the end of the batching slots (e.g. 5, 7, 9, 1, 2, 4, 4, 4, 4, 4, 4, ...). If you wish to fill the empty slots with zeros, you can add 0 to the end of the constant like so:
```
_5_7_9_1_2_4_0_Ea
```
### Example
Below is a fragment of a main.cpp file where batching is implemented using SEAL. 
```cpp
using SecureMint = TypeMint;

int main()
{
    vector<SecureMint> a = { _5_7_9_1_2_4_Ea, _3_4_13_11_9_2_Ea, _1_1_3_5_6_1_Ea};
    SecureMint b = _2_Ea;

    //Add 2 to each element in the vector
    for(size_t i = 0; i < a.size(); i++)
        a[i] += b;
    
    //Print the vector
    for(size_t i = 0; i < a.size(); i++)
        cout << e3::decrypt(a[i]) << "\n";
}
```
The example creates a vector of packed ciphertexts and adds each element in the vector to a cipertext 2. Note that 2 will be added to each slot in the packed ciphertexts.
The listing below shows the configuration file associated with this example:
```
password = hello_world
@sizes = 8

TypeMint : ring
{
	postfix = Ea
	encryption = seal
	encoder = batch
	polyModulusDegree = 15 # 2^15
	plaintextModulus = 65537 # 2
	
}
```
## Bridging
The performance of encrypted computation is enhanced by our novel methodology, bridging, that blends faster and restricted modular computation with slower and comprehensive bit-level computation. Experimental results show that bridging computation can lead to a performance improvement of more than two orders of magnitude.

Without bridging, if a program requires an unsupported operation in modular arithmetic (e.g. comparison), then the whole program must perform all computations using Bit-level arithmetic, severely degrading performance. Bridging allows the isolation of the computation requiring Bit-level arithmetic. For example, the expression _c+=(a<b)*a_ can use Bit-level arithmetic for the comparison only. The variables required by the comparison (a and b) must be of integral type. Nevertheless, the operands of multiplication can be implicitly cast to the modular type, allowing multiplication and addition to be executed in Modular arithmetic, resulting in a variable c of modular type.

The example below demonstrates the code of the same Fibonacci program with Bridged arithmetic: only _input_ and counter _i_ are declared as integral type **SecureInt**, while the others are replaced with the **SecureMint** type. The statement _r += (i++ == input) * a_ does implicit conversion from SecureInt to SecureMint; therefore Bitlevel multiplication (which is expensive) is not executed. Instead the native multiplication of ciphertexts is only required. Comparison between _i_ and _input_ is the slowest operation in the program. Its result is one encrypted bit which can naturally be casted to **SecureMint**, since 0 and 1 is a subset of the plaintext range. Casting of an integral type (Bit-level) into modular (FHE native) is possible, but not the other way around. Such operation is a summation of the encrypted bits of the integral type. This fragment of code shows an example of how casting from **SecureInt** to **SecureMint** is achieved in E3. 
```cpp
using SecureInt  = TypeUint<8>;
using SecureMint = TypeMint;

int main(){
SecureInt<8> i(0_e), input(7_e);
SecureMint  a(0_Ea), b(1_Ea), r(0_Ea);

 int max_iter = 10;
 while( max_iter-- ){
 r += (i++ == input) * a;
 std::swap(a,b);
 a += b; 16 } 
}
 std::cout << e3::decrypt(r) << ’\n’ ;
 }
```
## Ciphertext-Plaintext Operations
E3 also supports protected ciphertext-plaintext operations. The plaintexts are simply declared normally as signed or unsigned integers and included in the program's operations with variables of secure type such as **SecureInt**. 

The example listed below demonstrates how ciphertext-plaintext multiplication can be implemented in E3. Instead of declaring variable _b_ as a secure type, _b_ can be declared as a regular unsigned integer of bit-size 8. Then, the variables _a_ and _b_ can be multiplied and their result stored in the protected variable _res_. Alternatively, the variable _a_ can be multiplied directly by the integer 5

```cpp
using SecureInt  = TypeUint<8>;

int main()
{
    //Declare the input variables (bit size 8)
    SecureInt a = _4_Ep;
    int8_t b = 5;
    //Declare the output variable (bit size 8)
    SecureInt res = _0_Ep;
    //Perform multiplication
    res = a*b; 		//or res = a*5
    //Display the output
    cout << e3::decrypt(a) << "*" << to_string(b) << "=" << e3::decrypt(res) << "\n";
}
```
The configuration file associated with this example is:
```
password = hello_world
@circuitDB = tfhe
@sizes = 8

Type : circuit
{
	postfix = Ep
	postneg = En
	encryption = tfhe
}
```
When performing ciphertext-plaintext operations on packed ciphertexts, there are two methods to declare the plaintext. The first method is to declare the plaintext as a single integer, and the operation will then be performed on the integer with every slot in the packed ciphertext. For example,
```cpp
SecureInt a = _4_5_6_3_2_Ep;
int8_t b = 5;
SecureInt c = a * b  //This will return _20_25_30_15_10_
```
The second method is to declare the plaintext as a vector of values. Then, each element in the vector will be multiplied by the element in the corresponding slot of the packed ciphertext. For example:
```cpp
SecureInt a = _4_5_6_3_2_Ep;
vector<int8_t> = {4, 3, 2, 1, 3};
SecureInt c = a * b  //This will return _16_15_12_3_6_
```