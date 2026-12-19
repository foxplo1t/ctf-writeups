# SLRSA — crypto (460)

**Flag:** `FLAG{m4nd470ry_34sy_RSA_ch4ll3ng3_Have_fun}`

> All CTFs need an RSA challenge, so try this one!
>
> Author: Dimitris Toulis

Attachment: `crypto-slrsa.zip` (`chall.py`, `output.txt`).

## TL;DR

The modulus is `N = (p·q)²` and, crucially, `N` is **never published**. But each ciphertext satisfies `cᵢ = mᵢ^e mod N`, so `mᵢ^e − cᵢ` is a multiple of `N`. The GCD of the two known-plaintext pairs recovers `N` exactly. Then `pq = √N`, and the given `H = p − q` lets me solve for `p` and `q`. The totient of `p²q²` is `p(p−1)·q(q−1)`, and from there it's textbook decryption.

## Recon

`chall.py`:

```python
p = getPrime(512); q = getPrime(512)
e = 0x10001
N = (p * q) ** 2
# two known plaintexts encrypted, then the flag
c  = pow(bytes_to_long(FLAG), e, N)
H  = p - q
```

`output.txt` gives `e`, `(m1,c1)`, `(m2,c2)`, `c`, and `H = p − q`. The modulus `N` is **not** in the file — that's the whole puzzle.

## Vulnerability

Two things combine:

1. **`N` leaks through the known plaintexts.** Since `c1 = m1^e mod N`, the integer `m1^e − c1` is an exact multiple of `N` (same for the second pair). So:

   ```
   N = gcd(m1^e − c1,  m2^e − c2)
   ```

   This comes out to a clean 2048-bit value — exactly `(p·q)²`.

2. **`H = p − q` factors it.** With `pq = √N` and `p − q = H`:

   ```
   (p + q)² = H² + 4·pq   →   p+q,   then p and q
   ```

Because the modulus is `p²q²`, Euler's totient is `φ = p(p−1)·q(q−1)`, so `d = e⁻¹ mod φ` and `m = c^d mod N`.

## Solve

```python
import math

e = 65537
m1, c1 = (...)   # from output.txt
m2, c2 = (...)
c      = ...
H      = ...     # p - q (negative here, which is fine)

# 1) recover N from the known-plaintext multiples
N = math.gcd(pow(m1, e) - c1, pow(m2, e) - c2)
assert N.bit_length() == 2048

# 2) factor using pq = sqrt(N) and H = p - q
pq = math.isqrt(N);           assert pq * pq == N
spq = math.isqrt(H*H + 4*pq); assert spq*spq == H*H + 4*pq
p = (spq + H) // 2
q = (spq - H) // 2
assert p * q == pq

# 3) textbook RSA over modulus p^2 q^2
phi = p * (p - 1) * q * (q - 1)
d   = pow(e, -1, phi)
m   = pow(c, d, N)
print(m.to_bytes((m.bit_length() + 7)//8, "big").decode())
# FLAG{m4nd470ry_34sy_RSA_ch4ll3ng3_Have_fun}
```

## Flag

```
FLAG{m4nd470ry_34sy_RSA_ch4ll3ng3_Have_fun}
```

## What I learned

- Withholding `N` means nothing when you ship known-plaintext pairs: `m^e − c` is always a multiple of `N`, and a GCD of two of them recovers it (up to a tiny cofactor you can strip).
- Leaking `p − q` (or `p + q`) alongside `pq` is enough to factor via a quadratic — never hand out relations between the primes.
- For a squared modulus `p²q²`, remember `φ = p(p−1)q(q−1)`, not `(p−1)(q−1)`.
