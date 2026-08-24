# Hash-identifier
**What is a hash?**

->A cryptographic hash function takes any input — a single byte, a password, a 4GB video file — and produces a fixed-length output that looks like random garbage. Same input always gives the same output. Different inputs give different outputs. And critically: if you only have the output, you cannot work backwards to the input.



**A few properties that fall out of this:**

->Deterministic. Same input, same output, every single time. This is the whole reason hashes are useful — you can store the hash of a password, and when someone logs in you re-hash what they typed and compare.

->Fixed-length output. Whether you hash "a" or the entire Bible, MD5 always produces 32 hex characters. SHA-256 always produces 64. This length is the first big clue we use to identify which algorithm was used.

->One-way. You can go from password → hash, but not from hash → password. There is no "un-hash" button. The only way to figure out which password produced a hash is to guess passwords and hash them yourself until you get a match. That guessing is what hashcat does.

->Avalanche effect. Change one letter of the input and the entire output changes. "password" and "Password" produce hashes that share zero characters.


**Why hashes exist (the password storage problem)?**

Imagine you run a website. Users sign up with a password. The naive thing to do is store passwords in your database directly:


```
+----------+------------+
| username | password   |
+----------+------------+
| alice    | hunter2    |
| bob      | letmein    |
+----------+------------+
```
This is a catastrophe waiting to happen. The moment somebody breaches your database — and someone always eventually does — every user is exposed. Worse, since people reuse passwords across sites, the attacker now has the keys to Alice's bank, Alice's email, and Alice's Netflix.

The fix is to never store the password itself. Store its hash:

```
+----------+----------------------------------+
| username | password_hash                    |
+----------+----------------------------------+
| alice    | 5f4dcc3b5aa765d61d8327deb882cf99 |  ← MD5("hunter2")... if it were
| bob      | 0d107d09f5bbe40cade3de5c71e9e9b7 |     "password" (it isn't)
+----------+----------------------------------+
```
When Alice logs in, you hash what she just typed and compare it to the stored hash. If they match, she gets in. You never knew her password and you never have to.
The attacker who steals this database now has hashes, not passwords. They have to guess every password by hashing candidate passwords and comparing. With a fast hash like MD5, a modern GPU can try billions of guesses per second. With a slow hash like bcrypt, it can try only thousands. That's the entire reason modern systems use slow hashes — not because they're "more secure" in some abstract way, but because they make guessing expensive.

**The three signals a hash leaks about itself**



This is the heart of the tool. A hash string carries up to three clues about its own origin: its prefix, its length, and its character set. We use these in order, strongest first.

Signal 1: prefix (the strongest clue)
Modern password hashes use a self-describing format called PHC string format (PHC stands for "Password Hashing Competition," the contest that gave us Argon2 in 2015). A PHC string starts with a marker that announces the algorithm:
```
$argon2id$v=19$m=65536,t=3,p=4$c29tZXNhbHQ$RdescudvJCsgt3ub+b+dWRWJTmaaJObG
^^^^^^^^^^
 │
 └─ "I am an Argon2id hash. You don't have to guess.
```
```
$2b$12$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQNQy.uK4Of2T7G.VHvgvWK
^^^^
 │
 └─ "I am a bcrypt hash, variant 2b, cost factor 12."
```
When a hash announces itself like this, identification is essentially free — you just compare prefixes. The tool reports HIGH confidence for prefix matches because the hash literally told you what it is. The PHC spec is documented here if you want the full grammar.

Old hashes do not do this. MD5 and SHA-1 just give you the raw hex digest with no prefix. Which is why the modern shift to PHC was a big deal — it makes the system self-documenting.

 **length (the second-strongest clue)**


 
 Hash functions emit fixed-length output. If you see no prefix but you have 64 hex characters, you can be confident it came from one of the 256-bit hash family (SHA-256, SHA3-256, BLAKE2s-256, RIPEMD-256).
Each algorithm always emits the same number of bytes:
```
algorithm        bytes      hex chars
─────────────────────────────────────
MD5              16           32
SHA-1            20           40
SHA-224          28           56
SHA-256          32           64
SHA-384          48           96
SHA-512          64          128
```
**charset (used as a sanity check)**



The character set of the hash narrows things further. Three common alphabets show up:

Hex: only 0-9a-f (or 0-9A-F if uppercase). Used by raw MD5, SHA-family, NTLM, etc.
Base64-ish: 0-9A-Za-z+/=. Used by LDAP and some Java password formats.
crypt(3) base64: a peculiar alphabet ./0-9A-Za-z (note the . and / at the start, no = for padding). Used by bcrypt and the old Unix crypt formats.
A string with + in it is not a hex hash. A string with * followed by 40 uppercase hex characters is almost certainly MySQL5 (and only MySQL5 — because MySQL prints its hashes using the %02X C format specifier, which is uppercase-only).

Charset alone rarely identifies anything, but it's the tiebreaker that lets us rule things out. For example, the helper _is_mysql5 in the code refuses to match if the body is lowercase, because real MySQL5 output is always uppercase. Better to say "I don't know" than to lie with confidence.














