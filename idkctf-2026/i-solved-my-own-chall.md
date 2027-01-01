# [I Solved My Own Chall]

* **CTF Name:** idktheCTF 2026
* **Category:** OSINT
* **Challenge Author:** Qu1ck5h0t
* **Writeup Author:** Nakata Christian (n4ct) - TCP1P
* **Solve Date:** December 26, 2026

---

## Challenge Description

> I made this really cool crypto chall that I solved but now I can't find it anywhere lololol

**Attachment:** No Attachment

---

### Step 1: Initial Triage

There is no file or service attached, only a handle (`Qu1ck5h0t`) and a description. The description says the challenge was solved by its own author and then “can’t be found anywhere”, so it is probably deleted. That suggests two things to check: the author’s public presence, and any place where deleted content can still be recovered, such as version control history (GitHub).

First, we need to find Qu1ck5h0t's Github. Search for `idktheflag` team in `CTFtime` and open Qu1ck5h0t's profile. There, we'll found Qu1ck5h0t's Github account which is `https://github.com/Qu1ck5h0t`.

**Qu1ck5h0t's CTFtime profile**
![Qu1ck5h0t CTFtime](img/i-solved-my-own-chall-ctftime.webp)

**Qu1ck5h0t's GitHub repositories**
![GitHub repo](img/i-solved-my-own-chall-github.webp)

In GitHub, we can see what changes have been made to a repo through commit history. Now, which repo should we examine first? Obviously we'll start with the newest update repo which is `qu1ck5h0t.github.io`. In the commit history, we can see that on `December 26 2026` he added `ctf/writeups/writeup.html` in the commit `fahhh` (`22c40b0`), and then deleted it right after in the commit `new writeup fah` (`0b501fc`).

![Commit History](img/i-solved-my-own-chall-commit.webp)

And yep this is the right file. Look at the top of the file, he use `Qu1ck5h0t's writeups - I solved my own chall` as the title. Furthermore, this `ctf/writeups/writeup.html` file is not in the repo now, means this file is the one he deleted (`can't find anywhere`)

Examining the diff in this file (yes, I read the whole thing top to bottom), The only thing related to cryptography or CTF is the solving steps for this writeup he wrote.

![Step 1](img/i-solved-my-own-chall-1.webp)

![Step 2](img/i-solved-my-own-chall-2.webp)

Many will be confuse: If this is cryptography challenge, where are the numbers? Where are the equations? The answer is right in front of our eyes. Look closely to the "random characters" in the writeup. Those are not random at all. Those are images! GitHub stored images with `base64`. So he wasn't write the number into the writeup, instead he screenshotted it. How do I know it? Look closely into the characters in my previous image. We can see `src="data:image/png;base64`.

### Step 2: Retrieving the Deleted Challenge

Next, we need to extract these images from the commit history. The file was added in commit `22c40b0` (`fahhh`) and deleted in `0b501fc` (`new writeup fah`), so we read it from `22c40b0`, where it still exists:

```bash
git clone https://github.com/Qu1ck5h0t/qu1ck5h0t.github.io.git
cd qu1ck5h0t.github.io
git restore --source=22c40b0 ctf/writeups/writeup.html
```

Then decode every embedded `data:image/png;base64` URI back into a PNG file:

```python
import re, base64

html = open("ctf/writeups/writeup.html", encoding="utf-8").read()
for i, (ext, data) in enumerate(re.findall(r"data:image/(\w+);base64,([A-Za-z0-9+/=]+)", html)):
    open(f"img{i}.{ext}", "wb").write(base64.b64decode(data))
```

This gives three PNG files, and they are the whole challenge.

### Step 3: Reading the Screenshots

1. `img0.png`: the RSA values `n` (617 digits) and `c` (616 digits).
![IMG0](img/i-solved-my-own-chall-img0.webp)

2. `img1.png`:The encryption script, with the flag censored. It shows that `n = p * q` and `e = 65537`.
![IMG1](img/i-solved-my-own-chall-img1.webp)

3. `img2.png`: The prime `q`, mostly censored. Only the first 167 of about 309 digits are visible.
![IMG3](img/i-solved-my-own-chall-img3.webp)

The writeup text also mentions a method written as “c\*\*\*\*\*\*\*\*h’s method”. This is RSA with part of one prime known, so that is Coppersmith’s method.

The numbers only exist as pictures, and typing about 1,400 digits by hand is not an option, so I used an [image-to-text tool](https://www.imagetotext.info/) for **img0.png** and **img2.png** and got these results:

**img0.png**
```
n = 19227448310351052866524347849322313422589672156606532844304680013866033356014295898220480922903950738204548131228112 042922804431221474488293480662853744426837550943762234809190381984463044177998388501359982737260338803377622252219110567 444693295363607121167457243311316490167311536127966570186283993199423927267452147900819519625450489704324145630335585908 119719654114932788725649501263987843834835058913842209004135218856269870754803125240684321487873842134951495916236254693 904103833233563944076023891980670636745573926956217804574117541082373703794235142941132061416907019929199175596602943541
317267724700407543017
с = 97152928295504714038585182150314792668834215756894591819849878316844908683909481003510751182173536886953893190349131 914577817904117166138468322451448750990720377132307721467679947106240141312349920366896451251651042734437224029563059247 849008827777446984148388480078671020379854531009036433580705280511082808262698381253279293322051363020262900009204847807 353522539448234012272998296315237102294070293046292302582292928347477133713700065603953715775781538529288414064298958933 264205080210597921464465993026419822573928629333985369504465749710206757460336397990483814435507386277926901174540199887
03277812021693742661
```

**img1.png (without tools)**
```
n = p * q
e = 65537
flag = b'
c = pow(int.from_bytes(flag, "big"), e, n)
print(f"{n = }") print(f"{c = }")
```

**img2.png**
```
q = 147078326583991532198775131058785053638265324596883057095987983996196480451787224687794615447774454026721235459415692072779
53013120611245779305257463224507917648121089
n = р * q
e = 65537
```

### Step 4: Recovering the Prime with Coppersmith

We know the first 167 of the 309 digits of `q`, a little over half of the prime. That matters because Coppersmith’s method can recover the rest of an RSA prime when about half of its top bits are known.

The idea: write `q = q_high * 10^142 + x`, where `x` is the only unknown. We are looking for a small `x` that makes this number divide `n`. The solver builds a set of polynomials that share this solution and uses an algorithm called LLL to combine them into one with small coefficients, which can then be solved like a normal equation.

To check the answer, we only need `n % q == 0`. So this is the solver script:

```python
from flint import fmpz_mat, fmpz_poly

n = 19227448310351052866524347849322313422589672156606532844304680013866033356014295898220480922903950738204548131228112042922804431221474488293480662853744426837550943762234809190381984463044177998388501359982737260338803377622252219110567444693295363607121167457243311316490167311536127966570186283993199423927267452147900819519625450489704324145630335585908119719654114932788725649501263987843834835058913842209004135218856269870754803125240684321487873842134951495916236254693904103833233563944076023891980670636745573926956217804574117541082373703794235142941132061416907019929199175596602943541317267724700407543017  # 617 digits
c = 9715292829550471403858518215031479266883421575689459181984987831684490868390948100351075118217353688695389319034913191457781790411716613846832245144875099072037713230772146767994710624014131234992036689645125165104273443722402956305924784900882777744698414838848007867102037985453100903643358070528051108280826269838125327929332205136302026290000920484780735352253944823401227299829631523710229407029304629230258229292834747713371370006560395371577578153852928841406429895893326420508021059792146446599302641982257392862933398536950446574971020675746033639799048381443550738627792690117454019988703277812021693742661  # 616 digits
q_high = int("14707832658399153219877513105878505363826532459688305709598798399619648045178722468779461544777445402672123545941569207277953013120611245779305257463224507917648121089")
X = 10**142  # 142 unknown digits

# build the lattice (m = t = 8) and reduce it with LLL
f = fmpz_poly([q_high * X, 1])
polys = [n**(8 - u) * f**u for u in range(8)] + [fmpz_poly([0]*w + [1]) * f**8 for w in range(8)]
L = fmpz_mat([[int(g[i]) * X**i for i in range(16)] for g in polys]).lll()

# the shortest vector has x as a root
h = fmpz_poly([int(L[0, i]) // X**i for i in range(16)])
for fac, _ in h.factor()[1]:
    if fac.degree() == 1:
        q = q_high * X - int(fac[0]) // int(fac[1])
        if n % q == 0:
            d = pow(65537, -1, (n//q - 1) * (q - 1))
            m = pow(c, d, n)
            print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())
```

### Step 5: Decrypting the Flag

With `q` known, `p = n // q`, `phi = (p - 1) * (q - 1)`, `d = e^-1 mod phi` and `m = c^d mod n`. My first run did not give the flag. `q` was recovered without problems, but the script crashed while decoding the plaintext:

```
UnicodeDecodeError                        Traceback (most recent call last)

/tmp/ipykernel_1885/3903683483.py in <cell line: 0>()
    19             d = pow(65537, -1, (n//q - 1) * (q - 1))
    20             m = pow(c, d, n)
---> 21             print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())

UnicodeDecodeError: 'utf-8' codec can't decode byte 0xeb in position 1: invalid continuation byte
```

Since `q` divides `n`, `n` and `q` had to be correct, which left `c` as the suspect. Comparing it with the screenshot, I found that the image-to-text tool had read one `0` as `8`:

```
Wrong : ...834215756894591...
Correct : ...834215756094591...
```

The length was still 616 digits, so counting digits did not catch it. RSA decryption has no tolerance for errors: one wrong digit in `c` turns the whole plaintext into random bytes.

Here is the full solver with the corrected `c`:

```python
from flint import fmpz_mat, fmpz_poly

n = 19227448310351052866524347849322313422589672156606532844304680013866033356014295898220480922903950738204548131228112042922804431221474488293480662853744426837550943762234809190381984463044177998388501359982737260338803377622252219110567444693295363607121167457243311316490167311536127966570186283993199423927267452147900819519625450489704324145630335585908119719654114932788725649501263987843834835058913842209004135218856269870754803125240684321487873842134951495916236254693904103833233563944076023891980670636745573926956217804574117541082373703794235142941132061416907019929199175596602943541317267724700407543017  # 617 digits
c = 9715292829550471403858518215031479266883421575609459181984987831684490868390948100351075118217353688695389319034913191457781790411716613846832245144875099072037713230772146767994710624014131234992036689645125165104273443722402956305924784900882777744698414838848007867102037985453100903643358070528051108280826269838125327929332205136302026290000920484780735352253944823401227299829631523710229407029304629230258229292834747713371370006560395371577578153852928841406429895893326420508021059792146446599302641982257392862933398536950446574971020675746033639799048381443550738627792690117454019988703277812021693742661  # 616 digits
q_high = int("14707832658399153219877513105878505363826532459688305709598798399619648045178722468779461544777445402672123545941569207277953013120611245779305257463224507917648121089")
X = 10**142  # 142 unknown digits

# build the lattice (m = t = 8) and reduce it with LLL
f = fmpz_poly([q_high * X, 1])
polys = [n**(8 - u) * f**u for u in range(8)] + [fmpz_poly([0]*w + [1]) * f**8 for w in range(8)]
L = fmpz_mat([[int(g[i]) * X**i for i in range(16)] for g in polys]).lll()

# the shortest vector has x as a root
h = fmpz_poly([int(L[0, i]) // X**i for i in range(16)])
for fac, _ in h.factor()[1]:
    if fac.degree() == 1:
        q = q_high * X - int(fac[0]) // int(fac[1])
        if n % q == 0:
            d = pow(65537, -1, (n//q - 1) * (q - 1))
            m = pow(c, d, n)
            print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())
```

**Output:**

```
idk{c0pP3rsm1th_o3ly_usef00l_iff_yo_a_d4m_Ghub_L4rp3r}
```

---

**Flag:** `idk{c0pP3rsm1th_o3ly_usef00l_iff_yo_a_d4m_Ghub_L4rp3r}`