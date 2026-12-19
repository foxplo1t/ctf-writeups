# Randomware — crypto (493)

**Flag:** `FLAG{w3_sh0u1d_h4v3_us3d_a3s}`

> Some ransomware got into my machine and encrypted all of my files. I managed to recover the encryptor it used, can you get my data back?
>
> Author: papyrus

Attachment: `crypto-randomware.zip` (`encrypt.c`, `data.enc/` with `flag.txt.enc` and others).

## TL;DR

The "ransomware" is a home-made 16-byte block cipher in CBC mode. Two fatal mistakes: the key and IV come from `srand(4)` with a **hardcoded seed** (so they're deterministic — I regenerate the exact bytes with glibc's `rand()`), and every primitive is invertible (the S-box is an affine map plus a bit-rotate, the permutation is a fixed table). Build the inverse, run CBC decryption, read `flag.txt`.

## Recon

`encrypt.c` implements a custom cipher: 16-byte blocks, 4 rounds, CBC-style chaining (`state` starts as the IV and becomes the previous ciphertext block after each block).

```c
void enc_block(uint8_t *b) {
    for (i) b[i] ^= state[i];
    for (r = 0; r < 4; r++) {
        for (i) b[i] = sbox[b[i] ^ (uint8_t)(key[i] + r*31)];
        for (i) t[i] = b[perm[i]];     // fixed permutation
        memcpy(b, t, 16);
    }
    memcpy(state, b, 16);              // chain
}
```

Key and IV setup:

```c
srand(4); // hardcoded seed
for (i) key[i]   = rand();
for (i) state[i] = rand();
```

## Vulnerability

1. **Deterministic key/IV.** `srand(4)` is a constant, so `key[]` and `state[]` are fixed. I reproduce them by running the same `srand(4)`/`rand()` on Linux (glibc), which gives exactly the bytes the encryptor used:

   ```c
   srand(4);
   for (int i=0;i<16;i++) printf("%02x", (unsigned char)rand()); // key
   for (int i=0;i<16;i++) printf("%02x", (unsigned char)rand()); // state (IV)
   ```

   ```
   key   = dd33421ef319991b24794072ba0c6bae
   state = 766de915659c603745be62fa60a40e3d   (IV)
   ```

2. **Everything is invertible.** The S-box is `sbox[i] = rotl((i*167+13) ^ 0x5a, 3)` — affine then rotate, a bijection, so an inverse table exists. `perm` is a fixed permutation. So `enc_block` reverses cleanly: undo permute, undo S-box + key add, then XOR with the previous chaining block.

## Solve

```python
key   = bytes.fromhex("dd33421ef319991b24794072ba0c6bae")
IV    = bytes.fromhex("766de915659c603745be62fa60a40e3d")
perm  = [5,12,0,9,14,3,7,15,1,10,6,13,2,8,11,4]

sbox = [(((i*167+13) ^ 0x5a) << 3 | ((i*167+13) ^ 0x5a) >> 5) & 0xff for i in range(256)]
inv_sbox = [0]*256
for i, v in enumerate(sbox): inv_sbox[v] = i

def dec_block(c, prev):
    b = list(c)
    for r in range(3, -1, -1):
        pre = [0]*16
        for i in range(16): pre[perm[i]] = b[i]          # undo permute
        for i in range(16): b[i] = inv_sbox[pre[i]] ^ ((key[i] + r*31) & 0xff)
    return bytes(b[i] ^ prev[i] for i in range(16))       # undo chaining

data  = open("data.enc/flag.txt.enc", "rb").read()
out, prev = b"", IV
for off in range(0, len(data), 16):
    blk = data[off:off+16]
    out += dec_block(blk, prev)
    prev = blk                                            # CBC: prev = last ciphertext
pad = out[-1]
if 1 <= pad <= 16: out = out[:-pad]
print(out)
# ...FLAG{w3_sh0u1d_h4v3_us3d_a3s}...
```

## Flag

```
FLAG{w3_sh0u1d_h4v3_us3d_a3s}
```

## Dead ends

- The global `state` is never reset between files (it chains across the whole directory in `scandir`/`alphasort` order), so a file's very first block depends on the previous file's last ciphertext block. For files whose predecessor `.enc` wasn't shipped, that one leading block stays garbled — but the flag text lives in later blocks, so it's fully readable regardless.

## What I learned

- A fixed PRNG seed makes "random" keys and IVs reproducible — never seed with a constant.
- Rolling your own cipher out of invertible affine/rotate/permutation steps gives zero security; the flag name (`w3_sh0u1d_h4v3_us3d_a3s`) says it best.
