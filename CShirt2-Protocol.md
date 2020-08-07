# CShirt2 Protocol

+ Key Exchange: [CShirt2](https://github.com/geph-official/geph2/wiki/Protocol-spec:-CShirt2)

+ Packet Structure:

    Assume we are encrypting and obfuscating packet `unpadded`
    
    `lengthNonce := tp.getiWriteNonce()`
    
    `bodyNonce := tp.getiWriteNonce()`
    
    `lengthNonce` and `bodyNonce` are two incremental nonces, derived by increment method `tp.getiWriteNonce()`
    
    `padded`: `[padAmount] + pad + unpadded`, the first byte being the length of padding
    
    `length`: the length of `chacha20poly1305(padded, bodyNonce)` in two-byte big-endian format.
    
    Encrypted packet:
    
    `chacha20poly1305(length, lengthNonce) + chacha20poly1305(padded, bodyNonce)`
    
    To decrypt, we should first decrypt the first part to get `length`. 
    Then read `length` bytes to get the padded body `padded`.
    Then we look at the first byte of `padded`, trim the padding, and get original `unpadded` data.
