# Advent of Code(golf) 2026
12 December 2026

[tag]: advent-of-code, python, code-golf

It's about time I repeat the same challenge that I did [last year](https://russelldash332.github.io/posts/advent-of-code-golf-2025.html). This means I don't have to repeat the introduction and the context as to why I am doing this. Same rules, same Python, same everything!

<figure style="text-align: center;">
    <img src="../posts/media/itstime.gif" alt="It's time!" object-fit="contain" width="50%"/>
</figure>

All the basilisks can be found here: [AOC 2023](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2023/basilisk.py), [AOC 2024](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2024/basilisk.py), [AOC 2025](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2025/basilisk.py), [AOC 2026](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2026/basilisk.py).

## Day 1 - 142 bytes

<div class="aocgolf">

```python
from collections import*;C=Counter(map(int,open(0)));a,b,c,*_,d,e,f=C.most_common();print('Part 1:',a[0]*b[0]*c[0],'\nPart 2:',d[0]*e[0]*f[0])
```

</div>

A classic! Instead of sorting the items list of the `Counter` (by doing `sorted(C.items(),key=lambda x:x[1])`), we can use `Counter.most_common()` to sort them by (descending) frequency. Since we only need top 3 and bottom 3, we can use sequence unpacking `a,b,c,*_,d,e,f` to extract the six values accordingly.

## Day 2 - 112 bytes

<div class="aocgolf">

```python
S=[*map('rvbgyo'.index,input())];[[p:=0,[p:=p+6-(p+x)%6for x in S],print(f'Part {t}:',p),S.sort()]for t in(1,2)]
```

</div>

For part 1, the idea is to map `rogybv` into the index and then find the distance using basic arithmetic. However, for `r` you should map it to `6` instead of `0`. So it makes sense to make the initial string `_ogybvr` instead.

Then, when it comes to part 2, you realize that the optimal ordering is now `rvbgyo`, meaning you stack all `r`s first, then `v`s, and so on. So, I decided to modify the logic of part 1 to use `rvbgyo`, and then negate the added distance (still modulo 6).

Putting `S.sort()` last is such that when `t = 1`, it is preparing for `t = 2`. The second sort does nothing.

## Day 3 - 250 bytes

<div class="aocgolf">

```python
M=[*open(0)];H={(r,c)for r in range(len(M))for c in range(len(M[0])-1)if'.'>M[r][c]};[print(f'Part {t}:',sum((0,r-s==c-d>0,1)[t]*(((r+s-d+c)/2,(c+d-r+s)/2)in H)*(((r+s+d-c)/2,(c+d+r-s)/2)in H)for r,c in H for s,d in H if(r,c)>(s,d))//t)for t in(1,2)]
```

</div>

In a nutshell, loop through all the tree pairs instead of the $O(R^2C^2)$ bruteforce. For any two distinct tree pairs located at $(r, c)$ and $(s, d)$, if the two form a diagonal of the square, then the other two points are supposed to be located at $(\frac{r+s\pm(d-c)}{2}, \frac{c+d\pm(r-s)}{2})$, so we just check if both of them contain trees.

The one last gotcha with this method is handling symmetry. For part 1, we simply further filter if $r-s = c-d > 0$ because we want axis-aligned squares, so this ensures every square is counted once. However, for part 2 there is no such filter, and since a square has two diagonals, we divide the answer by 2 for the final answer.

**Honorable mention** goes to this code that I haven't found the source of. It's horrificly short, but assumes the input size of $141 \times 141$ and the sparsity of the trees in the input. Still, bitset trick never fails to amaze me.

<div class="aocgolf">

```python
for c in open(n:=0,'rb').read():n=n<<25%c|c%2
for k in 701,7**6:print(sum(((m:=n&n>>a*5)&m>>a*706%498461)%31for a in range(1,k)))
```

</div>

## Day 4 - 173 bytes

<div class="aocgolf">

```python
f=lambda s:min(i for i in range(1,len(s)+1)if all(len({*s[j::i]}-{'?'})<2for j in range(i)));print('Part 1:',sum(map(f,M:=open(0).read().split())),'\nPart 2:',f(''.join(M)))
```

</div>

Simpler to implement than yesterday's problem. Just brute-force all possible periods in $[1, n]$ and then for a given period $k$, check that for all $k$ modulos, all the characters at the same indices modulo $k$ are either all `'?'` or contains exactly one non-`'?'` character. Once we can find the answer for a given string, we simply sum all of these return values for part 1, but only return the answer for the joined string at part 2.

For example, if our string is `rog??rog?v` and $k = 3$, we check that for each modulos $0, 1, 2$ respectively, the collected characters are respectively `{'r', '?', 'o', 'v'}`, `{'o', '?', 'g'}`, `{'g', 'r', '?'}`, which is not a valid period since all of these sets contain multiple non-`?` characters at once. But, if $k = 5$, then the sets are `{'r'}`, `{'o'}`, `{'g'}`, `{'?'}`, and `{'?', 'v'}`. As mentioned previously, these are all valid sets, so $k = 5$ is a valid period.

## Day 5 - 340 bytes

<div class="aocgolf">

```python
S=input()[1:-1].split('] [');Q=[0];D=Q+[M:=9999]*M;[(y:=int(str(x)+p if p.isdigit()else str(x).replace(p[0],p[3])if'-'in p else[k:=ord(p[0])%6%4,z:=int(p[1:]if k<2else 1),*[x*z,x//z,x//10,oct(x)[2:]]][k+2]))<=M==D[y]!=D.__setitem__(y,D[x]+1)!=Q.append(y)for x in Q for p in S];print('Part 1:',sum(i for i in Q if D[i]<4),'\nPart 2:',sum(Q))
```

</div>

Essentially this is trying to do BFS once to solve both parts simultaneously. First, using `input()[1:-1].split('][')` is better than `[p[1:-1]for p in input().split()]`. Next, the BFS distance array values being set at 9999 except at index 0 (which is set at 0), is also fine because any number is reachable in at most 9999 steps (in fact, my input has maximum reachable steps of 12).

Next, the parsing. Ultimately it's about handling the six different cases into one, but the `[A->B]` and `[A]` are just entirely different because you have to convert `x` to its string form so I had to create some exceptions. Otherwise, you can precompute the next-state values safely without any type/indexing errors, and then just index on the correct case. I figured using `ord(p[0])%6%4` was the way to go because it maps `'*/bo'` to `[0, 1, 2, 3]` respectively.

Once we're done with the BFS, we just sum all the indices whose distance is at most 3 for part 1, and then since we never pop anything out of `Q`, this queue will contain all the reachable numbers exactly once, so we simply sum up the elements in `Q` to solve part 2.

## Day 6 - 735 bytes

<div class="aocgolf">

```python
Y=2026;R=[0,1,2,3];G={};F=G.setdefault;[[t:=s.split('-'),[F(a:=int(t[0]),[]).append(b)!=F(b,[]).append(a)for b in map(int,t[1].split(','))]]for s in open(0)];C=[i for i in G if len(G[i])<3]+R[1:];E=lambda s:[D:={s:0},Q:=[s],[v in D or[D:={**D,v:D[u]+1},Q.append(v)]for u in Q for v in G[u]],D][3];H=[*map(E,C)];print('Part 1:',Z:=max(set.intersection(*([M:=max(h.values()),{i for i in G if 2*h[i]==M}][1]for h in H[:4]))));a=H[c:=min(i for i in R if H[i][3]-H[i][1]>13)][Y];e=min(H[i][Y]-H[c][C[i]]for i in R if H[i][1]-H[i][2]>46);W=99+M;[print(f'Part 2: {x},{y}')for x in range(W)for y in range(W)if all((abs(p-x+(a+e)//2)+abs(q-y+(a-e)//2),abs(x-p)+abs(y-q))==(H[c][k+1],h[Y])for(p,q),k,h in zip(((47,30),(29,59),(56,35)),R,H[4:]))]
```

</div>

This is an excruciating one.

The first part of the code is to set up the connection graphs. In this case, I decided to use a dictionary of lists so we can use `G.setdefault` to populate the lists accordingly. Once done, notice that we had to perform BFS on multiple vertices, so I had to package this BFS into a lambda function that I called `E`. The array `H` is just all the BFS distance arrays when performing BFS on each of the 4 corners plus vertices `1,2,3`, a total of 7 BFS runs.

The center of the grid must have distance `M//2` to all the four corners, where `M` is the maximum Manhattan distance (from one corner to its opposite diagonal), so we can use `set.intersection` to find the one and only such index with that particular distance to all.

Part 2 is what made this golfing went haywire. You have the coordinates of lights `1,2,3` fixed at `((47,30),(29,59),(56,35))`, and you already have the distance of each of the three to every other points. The caveat of the challenge is that I have to try not to assume the grid size of $41 \times 41$, so I had to reverse engineer the length and width of the grid by using math.

Notice that the Manhattan distance from the three points to each other is fixed: 14, 47, and 51. This means I can exploit these values to find the two top corners' (top left and top right) coordinates. Since point 1 is on point 3's top left side, this means the Manhattan distance of the top left corner to point 3 versus the Manhattan distance of the top left corner to point 1 must differ by exactly 14. In the same way, the top right corner must be a point such that its Manhattan distance to point 1 must be exactly 47 more than the Manhattan distance to point 2. For each case, there's only 4 (and then 3) possible choices of the corners, so once we narrow it down we are able to find out the grid's dimensions.

Reusing the maximum Manhattan distance `M`, which is basically just the sum of the grid's width and length, we can bruteforce from `(0, 0)` to `(99+M, 99+M)` because the answer to part 2 is not going to be `M` away from lights `1,2,3`. But how do we check which point has the correct distance to `1,2,3` and the four corners?

Let's start with the four corners. We have done BFS before, so if the answer is $(x, y)$, the corner's position is $(p, q)$, and the BFS distance array is $D$ we know that $|x-p|+|y-q|=D[2026]$, but the corner's alone are not enough to narrow down as we might still have multiple candidates. This is the easy part anyways, so let's see what to do with the three points of interest `1,2,3`.

Earlier, when we have determined the top left and right corners, let's denote these corners as $c, d$. The length of the grid will be the Manhattan distance of such two corners, $D_c[d]$. Also, notice that $$D_c[2026]+D_d[2026] = D_c[d]+2(x-c_x) \Rightarrow x-c_x = \frac{D_c[2026]+D_d[2026]-D_c[d]}{2}$$ where $x-c_x$ is the relative vertical $x$-index of our answer (not the coordinate), which also means we can find its horizontal $y$-index (again, not the coordinate) by doing $$y-c_y = D_c[2026]-(x-c_x) = \frac{D_c[2026]-D_d[2026]+D_c[d]}{2}$$

In the code, I defined $a = D_c[2026]$ and $e = D_d[2026]-D_c[d]$, so we know that $x-c_x = \frac{a+e}{2}$ and $y-c_y = \frac{a-e}{2}$. Consequently, we can use $c_x$ and $c_y$ to add more constraints to our answer $(x, y)$: for a point of interest $(p, q)$, we have $D_c[(p, q)] = |p-c_x|+|q-c_y| = |p-x+\frac{a+e}{2}|+|q-y+\frac{a-e}{2}|$, thus our code checking the equality between `abs(p-x+(a+e)//2)+abs(q-y+(a-e)//2)` and `H[c][k+1]`.

With all these equations, it should be enough to narrow things down to exactly one point: our answer for part 2!

## Day 7 - 535 bytes

<div class="aocgolf">

```python
E=1e-8;B={};Z='~';C=lambda c:complex(*map(int,c.split(',')));f=lambda r,p,a,s:[k!=p!=r.update({k:r.get(k,0)-a*v})!=abs(r[k])<E!=r.pop(k)for k,v in s.items()];[[l:=len(c:=u.split()),r:={c[0]:1,Z:C(c[3])}if l<5else{c[0]:1,c[4]:-1,Z:C(c[2])}if l<6else{c[0]:-2,c[3]:1,c[5]:1},[f(r,p,r.pop(p),B[p])for p in B if p in r],[s:={k:v/r[p:=min(r)]for k,v in r.items()},[f(t,p,t.pop(p),s)for t in B.values()if p in t],B.update({p:s})]]for u in open(0)];[[z:=B[k][Z],print(f'Part {t}: {int(z.real)},{int(z.imag)}')]for k,t in(('SHOVEL',1),('X',2))]
```

</div>

Part 1 can be done by brute force, but not part 2. This is due to some equations having at least two unknowns, but a few of them actually resolves to a unique solution. Clearly, this boils down to solving a linear system. Since I can't import any external library like `z3` or `sympy`, guess I had to go nuclear and implement Gaussian elimination! Except this time the matrix is quite sparse so I didn't have to go all ham like what I did [here](https://github.com/RussellDash332/advent-of-code/blob/main/aoc-2023/basilisk.py#L48).

The population of the matrix is the simpler part of the problem, since you can just use the length of the tokens for each line of input and parse accordingly: `X is at 123,456` has 4 tokens, `Y is -2,+8 from X` has 5 tokens, and `Z is between X and Y` has 6 tokens. Here, I decided to use a dictionary of terms mapped to their coefficients, along with the sentinel term for the constants, combined into one as a complex number, so if the difference is `-2,+8` this gets parsed to `-2+8j`.

The harder part of the problem is combining the forward substitution and the backwards elimination in one go. Here, I decided to wrap one of the elementary row operation into a function `f` that we can use for both phases of the Gaussian elimination. The dictionary `B` in the code is a dictionary of dictionaries: one pivot term mapped to the sparse matrix entry with that term as the pivot.

What's worth noting is the choice of the sentinel term `'~'`. Since we're doing a forward elimination, the constant term should go last, meaning I have to choose a character that is after the uppercase letters, so using a sentinel like `'@'` will fail.

In the end, we simply check the sentinel term of the rows whose pivots are both `SHOVEL` and `X` to answer both parts.

> If you happen to be using `z3`, beware of using `z3.Int` since some hidden points are actually non-lattices, forcing you to use `z3.Real` or its equivalent.

## Day 8 - 191 bytes

<div class="aocgolf">

```python
S,s,t=open(0);L=len(S)-7;[print(f'Part {p+1}:',''.join(map(f:=lambda x:x>L and f((n:=round((2*x-2*L)**.5))*(n+3)//2+L-x)or S[x+5],range(u:=int(s[16:])+10**14*p,u+int(t[17:])))))for p in(0,1)]
```

</div>

Finally a short one! Again, I am aware there are shorter codes but they assume the password size and/or the seed size, which is what I try not to do.

Anyways, in this question, we will attempt to solve this question recursively. Suppose the length of the seed, denote as $S$, is $L$, then the character at index $x$ is indeed $S[x]$ if $x < L$. Else, let's see some of the patterns early on:

- Index $L$ is the same as index $0$, both indices sum to $L$
- Index $L+1$ is the same as index $2$, both indices sum to $L+3$
- Index $L+2$ is the same as index $1$, both indices sum to $L+3$
- Index $L+3$ is the same as index $4$, both indices sum to $L+7$
- Index $L+4$ is the same as index $3$, both indices sum to $L+7$
- Index $L+5$ is the same as index $2$, both indices sum to $L+7$
- Index $L+6$ is the same as index $6$, both indices sum to $L+12$
- Index $L+7$ is the same as index $5$, both indices sum to $L+12$
- Index $L+8$ is the same as index $4$, both indices sum to $L+12$
- Index $L+9$ is the same as index $3$, both indices sum to $L+12$

Notice that the pattern heavily relies on traingular numbers. So, if we group all the indices after $L-1$ by their indices sum, say group $n=0,1,2,\cdots$ will have the index and reference index sum to $L+\frac{(n+2)(n+3)}{2}-3=L+\frac{n(n+5)}{2}$. Then, notice that index $L-1+x$ will be in group $n$ if the next triangular number not less than $x$ is $T_{n+1} = \frac{(n+1)(n+2)}{2}$. This means, given $x$ we can reverse engineer which group number the index $L-1+x$ belongs to.

$$
\begin{align*}
x &\le \frac{(n+1)(n+2)}{2} \\
2x &\le n^2+3n+2 \\
n^2+3n+(2-2x) &\ge 0 \\
n &\ge \frac{\sqrt{9-4(2-2x)}-3}{2} \\
n &\ge \frac{\sqrt{8x+1}-3}{2} \\
\end{align*}
$$

which implies that given index $L-1+x$, the group number should be $\left\lceil\frac{\sqrt{8x+1}-3}{2}\right\rceil$. So, if now $x$ is the query index, the group number should be $\left\lceil\frac{\sqrt{8(x-L)+9}-3}{2}\right\rceil$, and since the input $x$ and the recursed $x'$ must sum to $L+\frac{n(n+5)}{2}$, we simply recurse to index $\frac{n(n+5)}{2}+L-x$.

After implementing this, I realized that starting from index 1 saves one or two more characters, and thus the code actually makes use of $x = x_{old}+1$ and therefore the group number becomes $\left\lceil\frac{\sqrt{8(x-L)+1}-1}{2}\right\rceil$ and the recursed index becomes $\frac{n(n+3)}{2}+L-x$, which is what you see in the current code above.

The next logic is parsing the input. Since there are only 3 lines, I can unpack to `S,s,t` and take the start value using `int(s[16:])`, the length value using `int(t[17:])`, and the seed `S` with the first 6 characters `'Seed: ` still being retained to save some more characters, thus the `S[x+5]` at the back case. Using `x>L and f(...)or S[x+5]` is shorter than `f(...)if x>L else S[x+5]` in this case since `f(...)` will never return an empty string and is therefore truthy, so the trick can be used.

Here's where the magic lies: we can remove the usage of `math.ceil` and cut ~25 characters by using this interesting property: $$\left\lceil\frac{\sqrt{8(x-L)+1}-1}{2}\right\rceil = \left\lceil\sqrt{2(x-L)+\frac{1}{4}}-\frac{1}{2}\right\rceil = \text{round}\left(\sqrt{2(x-L)}\right)$$

<details>
<summary>Here's proof</summary>
<div class="boxed">
Suppose this equal value is $n$, then by definition of ceiling $\lceil x \rceil$, we have $$n-1 < \sqrt{2(x-L)+\frac{1}{4}}-\frac{1}{2} \le n$$
or equivalently $$n-\frac{1}{2} < \sqrt{2(x-L)+\frac{1}{4}} \le n+\frac{1}{2}$$
At the same time, by definition of $\text{round}$, $$n-\frac{1}{2} \le \sqrt{2(x-L)} < n+\frac{1}{2}$$
So, squaring the last two inequalities will respectively yield $$n^2-n+\frac{1}{4} < 2(x-L)+\frac{1}{4} \le n^2+n+\frac{1}{4} \Rightarrow n^2-n < 2(x-L) \le n^2+n$$ and $$n^2-n+\frac{1}{4} \le 2(x-L) < n^2+n+\frac{1}{4}$$
Since $2(x-L)$ is an integer, its value will always be strictly larger than $n^2-n$ and not more than $n^2+n$, concluding that both inequalities are essentially the same.
</div>
</details>

## Day 9 - 520 bytes

<div class="aocgolf">

```python
L=len;D=[{-1,J:=-1000},{1,J},{-1,-J},{1,-J},x:={-1,1},y:={-J,J},x|y];E=enumerate;H={r-c*J:D[ord(s)%20%7]for r,x in E(open(0))for c,s in E(x)if'#'<s};Q=[1];[[[G:=H|{},[H.update({p:[z:={q for q in H[p]if-q in H.get(p+q,D)},C:={q for q in z if L(H[p+q])==2}][L(C)>1]})!=t>1==L(C)!=[f:=[p+min(C)],v:=p,L([L(H[u])==2!=f.append(g:=2*u-v+sum(H[v:=u]))for u in f])+1<L(H)!=H[p].discard(g-p)]for p in G],G!=H!=Q.append(1)]for e in Q]!=print(f'Part {t}:',sum(-~p*(3300221>>4*D.index(H[p])&15)for p in H if H[p]in D))for t in(1,2)]
```

</div>

I had fun golfing this one!

For part 1, we basically just try to keep looping through all cells in the grid. If a cell has exactly two neighboring confirmed traces, then then we can resolve the trace for that cell to connect to these exact two neighbors. Technically brute-force + while-loop. The hard part comes to part 2 where we have to actually form exactly one big loop.

Initially, I was solving part 2 with backtracking and [UFDS-with-rollback](https://github.com/RussellDash332/pytils/blob/main/ufds.py), which worked and was pretty fast (about 0.3s), but the code was EXTREMELY long because of the UFDS itself. However, I managed to find an entirely different idea to solve the problem.

Basically, for each non-obstacle grid, you list down all the possible neighbor cells that the trace connects with as a graph. Then, for each cell, we populate the neighbors that are confirmed to connect to this cell of interest. If there's exactly 2 of them, we know what trace to fill in for the cell. For example, this small grid below.

```text
F7
Lx
```

We see that for the cell at row 1 column 1 (0-indexed) or call it $(1, 1)$ (marked as `x`), its neighboring cells that connects to this cell is only the two at row 0 column 1 and row 1 column 0. So, we know that the trace has to be the one that connects $(0, 1)$ and $(1, 0)$, in this case a `J`. If we keep spamming the graph update until there's no longer an update, then part 1 is done.

Part 2 is the tricky one. Let's start with finding the cells who has one confirmed neighbor. If we follow the traces along its sole neighbor, we should be able to narrow down the candidate connections that actually closes the loop prematurely.

```text
F--7
|F7|
||||
||x.
||..
LJ.J
```

Let's use a new example, and this time let's focus on row 3 column 2, or $(3, 2)$ (marked as `x`). It has one confirmed neighbor at $(2, 2)$, so if we follow along, the cells here will have exactly two neighbors: **where we came from**, and **where it leads us to next**. In doing so, we'll go this route: $(3, 2) \rightarrow (2, 2) \rightarrow (1, 2) \rightarrow (1, 1) \rightarrow \ldots \rightarrow (2, 3) \rightarrow (3, 3)$. When we reach $(3, 3)$ notice that it still has 3 candidate connections: $(2, 3), (3, 2), (4, 3)$, which no longer has exactly two candidate neighbors, but we can rule out that $(3, 2) \leftrightarrow (3, 3)$ should not be connected because that would close the loop that we had via follow-along and leave some traces behind like $(5, 3)$. Then, in future iterations, it will pass $(3, 2)$ again but with one less candidate, so now that the valid candidates are only $(2, 2)$ and $(4, 2)$, we have no choice but to fill in $(3, 2)$ with `|`.

Now that we understand the main idea behind the solution, let's break down the golfed code one by one:

- **Storing the graph**. Instead of storing a map between a cell position to its list of neighbours, we store the list of directions instead as seen in `H={r-c*J:D[ord(s)%20%7]for r,x in E(open(0))for c,s in E(x)if'#'<s}`. But what's the `ord(s)%20%7` supposed to mean? Notice that the seven possible trace values: `|-F7LJ.` can be mapped to `[4, 5, 3, 1, 2, 0, 6]` respectively using this one particular trick! So instead of using a dictionary to store the cost mapping and the direction mapping, we just have a list of 7 values for both!
- **The direction list**. Using complex makes the most sense here, like storing `{1, -1j}` for traces going both downward and leftward, which corresponds to the `7` trace. However, since the value computation assures us that the grid size will not exceed 1000, we can instead multiply the column indices by 1000, and when computing the value we can just use `1+p` instead of `1+p.real+1000*p.imag`.
- **The cost list**. Essentially, we're now storing them as a list of 7 values `[13, 7, 11, 5, 2, 3, 0]`, and then index depending on which modulo of the trace's ASCII value is. However, instead of storing `[13,7,11,5,2,3,0][D.index(H[p])]` we can compress the values into a single hexadecimal number `0x325b7d` or `3300221` in decimal so we can query the position accordingly: `3300221>>4*D.index(H[p])&15`. For example if `D.index(H[p]) == 2` then we want the score of `11`, which means to get the `b` from `0x325b7d`. This is why we have to do bitshift by $4 \times 2 = 8$ times, and then get the last 4 bits using `&15`, so in the end we have `3300221>>8&15 == 11`.
- **The outer `while` loop**. As usual, we try to have a list and then keep appending something to it if the iteration still goes on. In this case I call it `Q`, and populate the list with some dummy `1` values to indicate that the process of checking the equality of old and new graphs `G == H` is still going on.
- **The "Part 2" `while` loop**. The same thing is being done during part 2's follow-along logic. Initially we have the pivot cell and the one neighbor in our "seen" frontier, so that's two cells. Then, as we follow along the path (repeatedly check if the current cell has two neighbors), we keep incrementing this "number of cells seen" and update the current and next cell positions. Suppose we're currently at `v` and the one confirmed neighbour is `u`, so `v` is at the list of `u`'s neighbors with exactly one other neighbor `g`. So, the next iteration must set our new current cell to be `u` and next one at `g`. Since the graph stores the directions instead, we have to offset the values accordingly, and I ended up with setting `g:=2*u-v+sum(H[v:=u])` because after obtaining `g`, `v` will be overwritten to be `u`. We simply need to add an overall guard on whether currently we are at part 2 of the question and whether there is exactly one confirmed neighbor for this pivot cell. Additionally, since `C` is the set of the confirmed candidates, if the length of `C` is exactly 1, then we can safely use `min(C)` instead of `C.pop()` which takes one more character.
- **The terminating cases**. If after the tracing we have not seen everything in the grid, then we know the direct connection between the sentinel cell and the first pivot cell is not valid, so we do `H[p].discard(g-p)` accordingly. This sentinel cell **might not** be adjacent to the pivot cell, but the discard logic should still work regardless since nothing will happen. How to compute the number of "seen" vertices is basically the number of the "Part 2" `while` loop iterations, plus the two original cells that we have precluded, thus the check `L(<while-loop>)+1 < L(H)`. Note that `+1` is used instead of `+2` because the list comprehension form of the `while` loop has one extra element.
- **Runtime**. The resulting ran my input in only about 3-4 seconds, which is pretty respectable since my initial golfed code took 2 minutes because it stores all the graphs in one long list. Apparently directly modifying `G` and `H` is the way to go, since you might have about 300 copies of similar graphs, each of size approximately $140 \times 140 = 19600$, that's just a lot of information to store! Copying the graph also requires consideration: `{**H}` versus `H|{}`, or `H.update(...)` versus `H:=H|{...}` (the latter took way too long). There were many other hidden considerations and attempts to optimize both length and runtime, and I ended up with this 520-byte menace.

Phew, that was a lot to explain. Do not expect to understand them at first glance, but I believe this is a sufficient and exhaustive breakdown :)

## Day 10 - 668 bytes

<div class="aocgolf">

```python
from heapq import*;E=enumerate;Z=O=1;[[Q:=[],R:=[],G:={-1},M:=A.split(),[[k:=r+c*1j,(Q if t>'@'else R if t>'.'else[]).append(k),t>'#'!=G.add(k)]for r,s in E(M)for c,t in E(s)],f:=tuple(Q),S:={},I:=S.get,U:=S.update,[[k:=len(F:=[(c(z),0,i,z)for i,z in E(q)]),U({s:0for s in q}),[[p:=heappop(F),g:=p[1]+1,u:=p[3],u!=y!=M.append(0),[g<I(x:=tuple(v+d*(v+d in G)for v in u)if tuple==type(u)else(u+d in G)*d+u,1e9)!=U({x:g})!=heappush(F,(g+c(x),g,k:=k+1,x))for d in(-1,-1j,1,1j)]]for _ in M if F],M:=[0]]for c,q,y in((lambda z:0,Q,0),(lambda z:max(map(I,z)),[tuple(R)],f))],Z:=Z*sum(map(I,R)),O:=O*S[f]]for A in open(0).read().split('\n\n')];print('Part 1:',Z,'\nPart 2:',O)
```

</div>

The question boils down to using the A\* algorithm. Part 1 can be done with BFS, but part 2 forces you to use A\*, so why not make both the same kind of graph search: the BFS is using priority queue instead of queue, but we only keep track of the current cost so far, while A\* uses the same priority queue, but now we keep track or current cost + heuristic cost.

Since the input consists of multiple regions, we need to split with double-newline characters first, thus the `open(0).read().split('\n\n')`. Now for each region `A`, they are further split by the newlines, so `M:=A.split()`.

```text
###################
#@#...#@....#@....#
#.#.#.#.###.#.#####
#...#.#.#.#.#.#...#  -> this is the first A as one long string "##...##\n#@#...#@..."
#.#####.#.#.#.#.#.#
#....S#...#S#...#S#
###################

#########################
#@..#.#@....#@..#.#@....#
#.###.#.#####.#.#.#####.#
#.....#.#...#.#.#.#.#...# -> this is the second A
#####.#.#.###.###.#.#.###
#....S#....S#....S#....S#
#########################
```

Instead of populating an adjacency graph, we just keep track of the positions of the non-obstacle cells in a set: enumerate `r,c` on the grid and see if `M[r][c]` is either `'S'`, `'@'`, or `'.'`. Since the possible characters when sorted are `['#', '.', '@', 'S']`, we can use `M[r][c]>'#'` to check.

We also have to populate the list of the robot positions and the list of shelter positions, which I respectively named `R` and `Q`. Once set, we will be basically doing the graph search twice using slightly different configurations:

- **Part 1: the BFS.** Instead of using the usual standard queue, we'll use the priority queue from `heapq` so the logic gets shared with the ones in part 2. The priority queue will mainly store just the distance travelled so far from the source, which means it's "the cost" and thus the heuristic essentially always equals to 0. The initial sources will be all the shelter positions, each one of them added into the queue with distance 0. There will be no end state, so just keep computing and populating the distance map. I used shelter positions as the sources instead of the robot positions for two reasons:
    - **Our heuristic for the A\* is the maximum BFS distance from all the points to their respective shelters**. This heuristic is guaranteed to be both admissible and consistent (see NUS AI courses like CS2109S or CS3243 if you have no idea what I'm larping here). Initially, I wanted to use greedy best-first search for part 2, which means we just keep minimizing the heuristic instead of `cost+heuristic`, but using the example was sufficient to conclude that the particular method will not always yield the optimal path.
    - **The BFS distance that we need is just the distance from robots to their respective shelters, which is the same as the distance from shelters to their respective robots.** Note that the input is already designed such that each robot has exactly one designated shelter, so we don't have to worry about possible crossings between the robots and the shelters.

- **Part 2: the A\*.** The initial sources will instead be the positions of all the robots combined into one tuple `tuple(R)` and the end state will be all the shelter positions, denoted as `f:=tuple(Q)`. Now that we have the distance-to-shelter (heuristic) array from part 1's BFS, we can use this on top of the current distance traveled (cost) as our priority queue main comparison key, which resembles the `cost+heuristic` design.

With these tiny differences in mind, I can design the parameters for both searches accordingly:

- `c`: the heuristic function for a given state `z`. For part 1, return `0`. For part 2, return `max(map(I, z))`, which means the maximum distance-from-shelter across all the points in the tuple `z`.
- `q`: the initial sources as a list. For part 1, all the shelter positions `Q`. For part 2, just one source, the compound state of the robot positions, so `[tuple(R)]` instead of `tuple(R)`. What happens next is the population `S`, the **shared** distance array for both parts, where each element in `q` will be added into `S` with value `0`, this the `U:=S.update` since using `S.__getitem__` takes more bytes of code.
    - An interesting thing to take note is how this approach allows `S` to store distances for both parts since the first part only deals with one cell position which is represented as a complex number `r+c*1j`, while the second part uses a tuple of such complex singletons `(r_1+c_1*1j, r_2+c_2*1j, ..., r_n+c_n*1j)`, so there won't be a conflict in value due to the type difference.
- `y`: the end state, if any. Since we don't need any in part 1, we can just set `y=0` since the valid points to be visited during the BFS won't be equal to `0` as `M[0][0]` is always a wall `'#'`. For part 2, we use `f` which was already defined as the compound state of the shelters, `tuple(Q)`.

Now, we're left with the happenings in the inner loop of the priority queue.

- Priority queue had to be used. If you go with the list-append approach and then repeatedly use `remove` on the minimum, it's going to take so much time, not even a minute is enough. Quadratic runtime really hurts in this case.
- I decided to reuse `M` that was only used once for the input parsing to `G` and then never again. With `M`, we can simulate a `while` loop on the priority queue with the checker `u!=y!=M.append(0)`. If `u != y`, we add another element to `M` to extend one more iteration. Otherwise, we don't append anything to `M` anymore. The issue is that for part 1, there is no stopper other than the priority queue being empty, so even with the existing `M` filled with the input rows, having extra elements in `M` doesn't matter. However, this matters for part 2 because when we hit `u == y`, the element of `M` that we are iterating on is not going to be the last one, so we have to reset `M` to `[0]` and the end of part 1 (doing the same in part 2 does nothing, but it's the optimal placement to save some bytees).
- Since the set `G` only stores the positions of the valid walkable cells, we can always iterate through the four directions `(-1,-1j,1,1j)` in this inner loop. For part 1, we want the transition `u -> u+d` if `u+d` is valid, else we stay. Similarly for part 2, we want the transition $(u_1, u_2, \ldots, u_n) \Rightarrow ((u_1+d \text{ if valid}(u_1+d) \text{ else } u_1), (u_2+d \text{ if valid}(u_2+d) \text{ else } u_2), \ldots, (u_n+d \text{ if valid}(u_n+d) \text{ else } u_n))$. The validity check is simply whether the point is also in `G`. Also, to initialize `G`, we can use `{-1}` instead of `set()` because `-1` will never be a valid cell position.
- Storing `(cost+heuristic, cost, node)` isn't enough because it is possible that there are two different nodes with the same `cost` and same `heuristic` (at least for my input), so the comparison of the priority queue nodes falls to `node`, which is not comparable because this is either a complex number, or a tuple of complex numbers. Therefore, we have to add another tiebreaker `k` which is the time of insertion of this particular element. So, we store `(cost+heuristic, cost, k, node)` instead as shown in the golfed code.

Finally, just handle the multiplication of the values obtained for each region `A` and then output the products accordingly. Boom!

## Day 11 - 461 bytes

<div class="aocgolf">

```python
A=Z=2026;E=[*open(0)];[[I:=[(A-1,A+1)],[[e:=_.split(),h:=1e99,l:=-h,e[-2]>'<'!=(l:=int(e[8])),e[-2]=='<'!=(h:=int(e[8])),v:=e[2]>'a',x:=int(e[2*-~v]),Z:=[Z,x+Z*(2*v-1)][l<Z<h],J:=sorted((s,t)for a,b in I for s,t in[(max((x-b,a-x)[v],l),min((x-a,b-x)[v],h)),(a,min(b,l+1)),(max(a,h-1),b)]if s<t),I:=[],[I.append(I and(a:=I[-1])[1]>j[0]!=I.pop()and(a[0],j[1])or j)for j in J]]for _ in E[::1-2*k]],print(f'Part {k+1}:',[Z,sum(b+~a for a,b in I)][k])]for k in(0,1)]
```

</div>

I have to say, using `eval` or `exec` for part 1 was extremely tempting, but then again rules are rules! And part 1 at first glance looks very different than part 2, so I was doubting whether they can be squashed into the same logic.

To start, I think it's easier to see the alternate version, which has 467 bytes.

<div class="aocgolf">

```python
A=Z=2026;E=[*open(0)];[[I:=[(A,A)],[[e:=_.split(),h:=1e99,l:=-h,e[-2]>'<'!=(l:=-~int(e[8])),e[-2]=='<'!=(h:=~-int(e[8])),v:=e[2]>'a',x:=int(e[2*-~v]),Z:=[Z,x+Z*(2*v-1)][l<=Z<=h],J:=sorted((s,t)for a,b in I for s,t in[(max((x-b,a-x)[v],l),min((x-a,b-x)[v],h)),(a,min(b,l-1)),(max(a,h+1),b)]if s<=t),I:=[],[I.append(I and-~(a:=I[-1])[1]>=j[0]!=I.pop()and[a[0],j[1]]or j)for j in J]]for _ in E[::1-2*k]],print(f'Part {k+1}:',[Z,sum(b-a+1for a,b in I)][k])]for k in(0,1)]
```

</div>

**Let's start with part 2:** how do we find all the values that when computed forward yields `2026`? To solve it, we have to represent these answers as intervals: initially you only have `[2026, 2026]`, and work backwards in reverse order of the instructions.

When these instructions come, here's what happens:

- `acc = acc + x`. If the result interval is $[a, b]$, we know that before this instruction the values lie in $[a-x, b-x]$
- `acc = x - acc`. If the result interval is $[a, b]$, we know that before this instruction the values lie in $[x-b, x-a]$. Notice the $x-b$ and $x-a$ swapping positions because $a \le b \Rightarrow x-b \le x-a$.
- Otherwise, let's set a check interval $[lo, hi]$ in which the rule is only applied if the previous value lies in $[lo, hi]$
    - For `... if acc < x`, we essentially set $[lo, hi]$ = $(-\infty, x-1]$.
    - For `... if acc > x`, we essentially set $[lo, hi]$ = $[x+1, \infty)$
- Back to the instructions with no `if` keyword, this is essentially the same case as above but $[lo, hi] = (-\infty, \infty)$, so we can squash all of these cases into one single statement! Also, in the code, I set `\infty` as `1e99` since `1e9` will not be big enough considering the answer is able to reach trillions.

Suppose we deal with the addition case first. We have $$acc_{new} = \begin{cases}
acc_{old}+x & \text{if } acc_{old} \in [lo, hi] \\
acc_{old} & \text{otherwise}
\end{cases}$$

If $acc_{old} \in [lo, hi]$, since $a \le acc_{new} \le b$, we have $a-x \le acc_{old} \le b-x$ and $lo \le acc_{old} \le hi$, meaning in when combined we have $$\max(a-x, lo) \le acc_{old} \le \min(b-x, hi)$$

Otherwise, we have $a \le acc_{old} \le b$, but we also have either $acc_{old} \ge hi+1$ or $acc_{old} \le lo-1$, therefore we have $$acc_{old} \in [\max(a, hi+1), b] \cup [a, \min(b, lo-1)]$$

Therefore, combining both subcases, if $acc_{new} \in [a, b]$, we have $$acc_{old} \in [\max(a-x, lo), \min(b-x, hi)] \cup [\max(a, hi+1), b] \cup [a, \min(b, lo-1)]$$

Now the subtraction case. We have $$acc_{new} = \begin{cases}
x-acc_{old} & \text{if } acc_{old} \in [lo, hi] \\
acc_{old} & \text{otherwise}
\end{cases}$$

With similar casework as the addition, we have $$acc_{old} \in [\max(x-b, lo), \min(x-a, hi)] \cup [\max(a, hi+1), b] \cup [a, \min(b, lo-1)]$$

Some of these intervals might be empty because the right endpoint is lower than the left endpoint, we have to filter accordingly as seen in `(s,t)for a,b in I for s,t in[(max((x-b,a-x)[v],l),min((x-a,b-x)[v],h)),(a,min(b,l-1)),(max(a,h+1),b)]if s<=t`. Here, `v` indicates whether it's a addition or subtraction by checking the term after the sign is a number or `acc` itself.

So now that we have processed each interval to the next interval(s), how do we merge them? Well, good thing I had already did a long explanation on this last year, so [go check it out](https://russelldash332.github.io/posts/advent-of-code-golf-2025.html#day-5-295-bytes). This time, there were some additional tweaks done and hopefully a permanent upgrade.

Previously the individual merge's check was `r.append(r and(a:=r[-1])[1]>=j[0]<=j[1]>=a[0]and[r.pop(),min(a[0],j[0]),max(a[1],j[1])][1:]or j)`. Now we can shorten it to `I.append(I and-~(a:=I[-1])[1]>=j[0]!=I.pop()and[a[0],j[1]]or j))` due to several reasons:

- `I.pop()` is always an interval, so we can move it out of the list and chain with the `!=` sign to avoid doing the `[1:]` slicing.
- Only now I realize that for both this day and 2025 Day 5, the intervals are only for integers, meaning merging `[a, b]` and `[b+1, c]` will result in `[a, c]` instead of remaining the same. I didn't have to do this last year because the intervals were not that many so I saved more characters, but this time it's a tad more crucial to reduce the number of intervals whenever you can, thus the check is now `-~a[1]>=j[0]` instead of the usual `a[1]>=j[0]`. A necessary sacrifice.
- This is also something that only now I realize: note that `a` is the already existing interval in the list, and `j` is the incoming interval to be added to `I`. We know that `j[0]<=j[1]` due to the interval being non-empty. Since we have sorted `J` by their left endpoint (and then their right endpoint), we know that `a`'s left endpoint will be guaranteed to never be higher than `j`'s left endpoint, so we know that `a[0]<=j[0]` is guaranteed. As such, the only blocker to when the two intervals don't get merge is when `a[1]<j[0]`, which is why we can finally eliminate the entire `<=j[1]>=a[0]` segment, and change `min(a[0],j[0])` to `a[0]`.
- However, we don't know whether `a[1]` or `j[1]` is greater, so normally we have to keep the `max(a[1],j[1])`. This is the subtle part, but notice that all the intervals we represent in `I` or `J` **at all times are non-overlapping**, just possibly adjacent. As such, we can always safely use `j[1]`, but of course this is **not generalizable when the input intervals overlap**.

Here's a quick showcase on how the intervals are never overlapping at any point of time. We know that for a given $[a, b]$, the inverse interval is $$f^{-1}(a, b) = [\max(x-b, lo), \min(x-a, hi)] \cup [\max(a, hi+1), b] \cup [a, \min(b, lo-1)]$$

Notice that these three set are pairwise non-overlapping, as the first is kept within $[lo, hi]$, the second always to the right of $hi$, and the last one to the left of $lo$.

Now, suppose there is another interval $[a', b']$. We know that this doesn't overlap with $[a, b]$, but how do we tell of their inverses don't overlap too? Suppose the contrary, meaning there is a value $t$ that belongs to both $f^{-1}(a, b)$ and $f^{-1}(a', b')$, therefore $f(t) \in [a, b] \cap [a', b'] = \emptyset$, completing our proof.

> You learn something new every day (in this case, every year), I guess?

Finally, after "upgrading" the interval merging code, all that's left is to settle the iteration direction for both parts. Since part 1 requires forward iteration and part 2 requires backward iteration, we set the iterated list to be `E[::1-2*k]` where `k==0` for part 1 and `k==1` for part 2. Consequently, we have to perform the forward evaluation of `2026` and the reverse engineering of `2026` twice. We can simply take the eval result `Z` in part 1 and the interval length sum `sum(b-a+1for a,b in I)` in part 2 using simple array indexing.

We're missing one last step: the conversion from 467 bytes to 461 bytes. The distinction comes from how we represent the intervals: closed intervals vs open intervals! From previously representing `[2026, 2026]`, we do `(2025, 2027)`. This way, we can eliminate the need of `-~` and `~-` when updating the bounds when `if` keyword is present. Since now we want to have $lo < acc < hi$ instead of the old $lo \le acc \le hi$.

Next, the casework for the "otherwise" case. We have $a < acc_{old} < b$ and now we have either $acc_{old} \ge hi$ or $acc_{old} \le lo$, thus the sign changed from `(max(a,h+1),b)` to `(max(a,h-1),b)`. Similarly `(a,min(b,l-1))` to `(a,min(b,l+1))` because now they are representative of open intervals. The condition for the merging is also shorter because now two intervals $(a, b)$ and $(c \ge a, d)$ are merged when `c > b`, like $(2025, 2027)$ and $(2026, 2028)$ which are adjacent.

In the end, the length of the interval $(a, b)$ in the result is changed from `b-a+1` to `b-a-1` or equivalently `b+~a`, before we sum them all to obtain the final answer for part 2.

## Day 12 - 508 bytes

<div class="aocgolf">

```python
from functools import*;I=1e99;e='\n';g={n[-3]:[s:=e*-~w.find(e),z+s,w+s]for n,w,z in zip(*[iter(open(0).read().split(e*2))]*3)};k=(-1,S:=len(s),-S,1);m=S//2-1;q=-~S*m;f=cache(lambda r,d,l:[t:=g[r],D:={(q+m*d,d):0},Q:=[*D],[t[(l>0)+1][u]>'#'!=D.get(y:=(u,v),I)>(x:=D[p,d]+w)!=D.update({y:x})!=Q.append(y)for p,d in Q for u,v,w in l and[(p,*z)for z in zip(k,f(t[2][p],d,l-1))]+[(p+d,-d,1)]or[(p+a,d,1)for a in k]]]and[D.get((q+m*a,[d,a][l>0]),I)for a in k]);print('Part 1:',f('T',-1,9)[3],'\nPart 2: THE END!')
```

</div>

> **Update 13 December 2026:** Most of my explanation below will mainly originate from the first cut code below, which has 796 bytes because it's non-recursive and works for rectangle grids. Little did I know the question explicitly states that the grids will be square, so this is no longer an input assumption. The main idea of the transition remains the same, just that there are more small tricks due to the fact that the grids are all squares with the same size. Time to sleep now :)

<div class="aocgolf">

```python
Z=range(4);E=enumerate;K=-1j,-1,1,1j;I=1e99;L=lambda u,i,d,g:(D.get(v:=(u,i),I)>d)*(u in g)and D.__setitem__(v,d)!=Q.append(v);G={n[-3]:[R:=len(m:=z.split())//2,C:=len(m[0])//2,H:={r+c*1jfor r,s in E(m)for c,t in E(s)if'#'<t},P:=[R*(d.real+1)+C*(d.imag+1)*1jfor d in K]]and[{r+c*1j:t for r,s in E(w.split())for c,t in E(s)},P,[[D:={(s,0):0},Q:=[*D],[L(u[0]+d,0,D[u]+1,H)for u in Q for d in K],[D.get((v,0),I)for v in P]][3]for s in P]]for n,w,z in zip(*[iter(open(0).read().strip().split('\n\n'))]*3)};[[R:={p:[[D:={(c[s],s):0},Q:=[*D],[L(u,j,D[u,i]+G[m[u]][2][i][j],m)!=L(u+K[i],3-i,D[u,i]+1,m)for u,i in Q for j in Z],[D.get((c[j],j),I)for j in Z]][3]for s in Z]for p,(m,c,_)in G.items()},[G[p].__setitem__(2,R[p])for p in G]]for _ in'.'*9];print('Part 1:',G['T'][2][0][3],'\nPart 2: THE END!')
```

</div>

Today's puzzle made me contemplate if I should assume grid size next time, since for the past few days, all of them are squares with some odd-number length (past few days were something like $141 \times 141$ and now $19 \times 19$). Now that I have tried to generalize it, the code becomes longer than I thought.

Note that every room's mundane map has openings only at the four midpoints of the grid's edges. This is why I defined them to be `P:=[R*(d.real+1)+C*(d.imag+1)*1jfor d in K]`. Since the grid width is odd, `R = rows//2` will indicate the two vertical middle points' row-index. Same for the other two point's column-index using `C = cols//2`. For example, for a $5 \times 9$, the middle row is index 2, the middle column is index 4. Then, for `rows-1` and `cols-1`, this is basically just `R*2` and `C*2`. Therefore, I want to have $[(R, 0), (0, C), (2R, C), (R, 2C)]$ in this specific order. The multipler for the rows are $[1, 0, 2, 1]$ which matches the real part of the direction tuple $(-i, -1, 1, i)$ with each value being added by 1. The same goes for the columns.

Now that we have the starting points, the next objective is to find the pairwise distance of these four points, possibly $\infty$ due to dead-ends, thus the BFS logic embedded inside. The end product is a $4 \times 4$ array that stores the pairwise distances. Other than this 2D-array, we should also have already parsed the recursive map using the same `complex`+`enumerate` trick.

The hardest part is figuring the recursive expansion. Taking from the problem statement, the first ten rows of the example grid when expanded once from `T`, separated in 5-by-5s for readability:

```text
Room "9"
(0+2j, 1)
  |
  v
##.##  ##.##  ##.##  ##.##  ##.##
###.#  #..##  ##..#  ##..#  ###.#     Room "9"
..#..  ..#..  ..#..  ..#..  ..#.. <-- (2+4j, 3)
#.###  ##..#  #..##  #..##  #.###
##.##  ##.##  ##.##  ##.##  ##.##

##.##  ##.##  ##.##  ##.##  ##.##
#..##  ###.#  #..##  ###.#  ##..#     Room "t"
..#..  ..#..  ..#..  ..#..  ..#.. <-- (2+4j, 3)
##..#  #.###  ##..#  #.###  #..##
##.##  ##.##  ##.##  ##.##  ##.##
                ^
                |
             Room "t"
             (4+2j, 2)
```

The coordinates in these labels refer to positions in the parent's recursive map, not coordinates within the displayed child maze. The second component identifies the side through which we enter that child room: 0 for left, 1 for top, 2 for bottom, and 3 for right.

For each room and each entry side $i$, we now need to calculate the shortest distances to all four exit sides. This time, however, we are not working with individual cells. Instead, we construct a graph whose vertices are pairs $(u,i)$, where $u$ is a child-room position in the parent's recursive map and $i$ is the side through which we entered that child room.

There are two kinds of transitions to handle:

- `L(u,j,D[u,i]+G[m[u]][2][i][j],m)`: **moving inside a child room**. We can enter a child room through side $i$ and leave through side $j$. The cost is simply the previously calculated distance $dist_{child}[i][j]$. In terms of graph states, this is the transition $(u,i) \rightarrow (u,j)$.
- `L(u+K[i],3-i,D[u,i]+1,m)`: **moving between adjacent child rooms**. We can cross the doorway through side $i$ into the neighboring child room at position $u+K[i]$. We enter that neighboring room through its opposite side, $3-i$. Since the two doorway cells are adjacent, this transition costs 1: $(u,i) \rightarrow (u+K[i],3-i)$.

The important observation is that we never need to look inside a child room again. Its entire internal structure has already been summarized by its $4 \times 4$ distance matrix.

We make use of the [SPFA (Shortest Path Faster Algorithm)](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm#Improvements), which is a queue-based implementation of Bellman–Ford's repeated relaxation. Once the algorithm finishes, the distances to $(P[j], j)$ give us the four possible exit distances. The relaxation logic is packaged in the function `L`, which I also used for the earlier BFS.

Repeating this for all four starting sides produces another $4 \times 4$ distance matrix, this time describing the expanded room. We can then replace the old matrices with the newly calculated ones and repeat the process. In this problem, we need 9 expansions, so we simply run this procedure 9 times.

This is the key to avoiding the enormous expanded grid: regardless of how many times a room is expanded, we only ever store $4 \times 4$ distance matrices per room type. The actual maze is never constructed.

After all the iterations, we output the answer to part 1 by doing `G['T'][2][0][3]`. Indexing `G['T'][2]` to obtain the current distance matrix for room `T`, and then we check from side 0 to side 3 by doing two more indexings. As usual, to end all things off, `'Part 2: THE END!'`.

I will probably update this particular part again with the recursive version, which is very promising to be a much shorter code. Until then, congrats for reading the article this far and see you in Advent of Code 2027 for more golfed codes!