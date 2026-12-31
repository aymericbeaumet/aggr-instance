---
title: Why I love Julia
link: https://blog.ofdisorder.de/blogs/006.html
source: hnrss-org
published: 2026-12-30T09:22:20Z
updated: 2026-12-30T09:22:20Z
first_seen: 2026-12-31T09:15:03.140523758Z
authors:
- ndr
content: extracted
html: 2026-12-30-why-i-love-julia.html
remote_preview:
  url: https://blog.ofdisorder.de/blogs/006-001.png
  alt: Generated surface plot. It is a folded kite, with the minima around the line between (0.3, 0) and (0, 0.6)
---

*Alt: 7 good reasons to switch to Julia*

[Julia](https://github.com/JuliaLang/julia) is a free and open source high level programming language. It is dynamically typed (but you don’t have to), is JIT compiled in LLVM (but you don’t have to) and borrows heavily from functional programming (but with mutable structs). Are you confused yet?

I was, let’s say, *unwillingly* introduced to this language, trying to understand some JuliaHEP code, and trying to do any scientific computing in any language ever since that has been a disappointing experience. Here’s everything I’ve tried so far:

- CPP
- Rust
- Python
- R
- MATLAB

And none of them come even close: CPP and MATLAB are stuck in package manager hell; CPP, Rust and Python don’t support matrices cleanly; R, MATLAB and Python are just slow.

Nothing does everything as effortlessly and yet quickly like Julia does. So, here’s 7 (heavily opinionated) good reasons to switch to Julia:

### 1. Code Clarity:

All loops in 0-indexed programming are, in my opinion, uglier because the last index is `arr.size() - 1`, and `arr[n]` is actually the `n-1` st element. Julia is 1 indexed, making for much cleaner (and intuitive) DP code, and loops in general.

For example, here’s good old levenshtein distance in Julia:

```julia
function lev(s::AbstractString, t::AbstractString)
    ls = length(s)
    lt = length(t)
    matr = zeros(Int, ls + 1, lt + 1)

    for i in 0:ls
        matr[i+1, 1] = i
    end
    for j in 0:lt
        matr[1, j+1] = j
    end

    for i in 1:ls
        for j in 1:lt
            cost = (s[i] == t[j] ? 0 : 1)
            matr[i + 1, j + 1] = min(
                matr[i, j + 1] + 1,
                matr[i + 1, j] + 1,
                matr[i, j] + cost)
        end
    end
    return matr[ls + 1, lt + 1]
end
```

and here’s the same code in CPP:

```cpp
int lev(string s, string t){
    int ls = s.size();
    int lt = t.size();

    vector<vector<int>> ret(ls+1, vector<int>(lt+1, 0));
   
    for(int i = 0; i < ls+1; i++) {ret[i][0] = i;}
    for(int j = 0; j < lt+1; j++) {ret[0][j] = j;}

    for(int i = 1; i <= ls; i++){
        for(int j = 1; j <= lt; j++){
            int cost = !(s[i-1] == t[j-1]);
            ret[i][j] = min({
                ret[i - 1][j] + 1,
                ret[i][j - 1] + 1,
                ret[i - 1][j - 1] + cost
            });
        }
    }

    return ret[ls][lt];
}
```

and hopefully, it is obvious how much messier CPP is: both because of longer loop arguments, and the curly braces spam.

Julia solves the curly brace problem with the `end` keyword: which is the block structure for both structs and functions, much like `{}` in cpp: and is essentially the same as lua. It solves python/haskell’s reliance on indentation, which is often messy and editor-centric, and I think makes logic flow *way* more natural.

Not everything needs rigid typing either: variables get typed to the value they are assigned, and abstract structures which can handle specifics, like `AbstractFloat` handling both `Float32` and `BigFloat`, with the only difference being SIMD storage vs Heap allocation (Which still motivates static typing for speed!).

I think Julia code is a good bit more readable than any other language I’ve used (except maybe Ruby).

### 2. Distribution:

Julia has an incredible package manager: `Pkg`. Everything you need for the language can be downloaded straight from:

```bash
duck@Artemis:~$ julia
julia> ]
(@v1.13) pkg> add Flux
```

and it fetches the dependencies, fixes clashes, precompiles everything for you, and then cleans up after itself. It’s beautiful! I have no idea how *so many* modern languages get this wrong.

You can use Pkg in your programs using:

```julia
using Pkg
Pkg.status()
```

Which is incredibly useful because `Pkg` supports project specific environments, so you can `Pkg.activate("./"); Pkg.instantiate()` at the beginning of your main script, and `Pkg.activate()` at the end of your script to return to default environment, and distribute it freely.

It is much like `pip` - only better. `Pkg.update()` automatically updates all your packages. I don’t have to upgrade everything one-by-one or use a `pip list --outdated` workaround.

And this doesn’t just apply to packages, Julia itself is distributed using `juliaup` by default, its free and open source version manager, and whenever there’s an update:

```bash
duck@Artemis:~$ juliaup update
# Fetches the latest Julia version and cleans up older version
duck@Artemis:~$ julia
julia> ]
(@v1.13) pkg> update
# Brings all my packages to the latest version
```

Python couldn’t dream of an update workflow so smooth.

### 3. Scientific Computing:

Everything up until now had been highly arguable: But Julia is objectively a scientific computing workhorse. For data science or machine learning tasks, it is ridiculously optimized and fabulously simple.

Let’s take the example of a small 31 parameter neural network:

```plaintext
___         __________     ____          _____________     ____
|1|         |-1  0  1|     |-1|          |-1  0  1 -1|     | 0|
|2|   ->    | 2 -1  0|  +  | 0|    ->    | 2 -1  2  0|  +  | 1|
|3|         |-2  3 -1|     |-1|          |-2  2 -1  1|     |-1|
---         | 0 -1  0|     | 0|          -------------     ----
            ----------     ----
x_in               layer 1                       layer 2
```

In Julia, this whole mess looks like:

```julia
x_in = 1:3
w1 = [-1 0 1; 2 -1 0; -2 3 -1; 0 -1 0]
b1 = [-1 0]
b1 = vcat(b1', b1')
# b1 = [-1; 0; -1; 0] would work too! Just showcasing tools here!

w2 = [-1 0 1 -1; 2 -1 2 0; -2 2 -1 1]
# w2 = Matrix(CSV.read("NN.csv", DataFrame))
b2 = [0; 1; -1]

x_out = w2 * (w1 * x_in .+ b1) .+ b2
```

This is how simple the concept of neural networks is, mathematically speaking. Let’s do something fun with this: Let’s try to plot the output’s distance from the origin as a function of x\_in. This should allow us to use a bunch of cool features from Julia.

```julia
using Plots
w1 = [-1 0 1; 2 -1 0; -2 3 -1; 0 -1 0]
b1 = [-1; 0; -1; 0]
w2 = [-1 0 1 -1; 2 -1 2 0; -2 2 -1 1]
b2 = [0; 1; -1]

rang = 0:0.01:1
x_out = zeros(Float64, 101, 101, 6)
for i in rang, j in rang
    for k in 0:0.2:1
        x_in = [i; j; k]
        temp = w2 * (w1 * x_in .+ b1) + b2
        x_out[round(Int, i*100)+1, round(Int, j*100)+1, round(Int, k*5)+1] = sqrt.(temp' * temp)
    end
end

p1 = plot()
for k in axes(x_out, 3)
    p1 = surface!(Vector(rang), Vector(rang), x_out[:, :, k])
end
display(p1)
```

The output plot looks like:

![Generated surface plot. It is a folded kite, with the minima around the line between (0.3, 0) and (0, 0.6)](https://blog.ofdisorder.de/blogs/006-001.png)

Notice how insanely short that code is! Now let me tell you everything I was able to hide inside that tiny patch of code:

- **3D Matrices**: Functions in Julia natively support multi-level matrices, meaning I can use x\_out\[:, :, index\] like a regular 2d matrix, or push an entire vector into x\[index, :, index\] if I’d like.

- **Typecasting in Functions**: For mathematical functions, I can just call `function(Int, args...)` if I want the output to be typecasted into an integer. This saves on bracket glut near the end of functions.

- **Adjoint**: `Vector'` converts a column vector into a row vector: Notably, this is different from `reshape(Vec, size(Vec, 2), size(Vec, 1))`

- **Broadcasting**: Notice the `.` in `size.(temp' * temp)`: It indicates broadcasting, allowing a function to act on each element of the vector (or matrix!)

  This is an insanely powerful tool. `a * b` is vector multiplication, but `a .* b` is elementwise multiplication. Minimum value enforcement becomes `Vec = max.(Vec, ε)`. Repeating an operation over a Matrix is just `vector_operation.(Matrix)`. A full line of broadcasting operations is just `@. x = y^2 + z^2`: allowing you to treat vectors as variables.

- **Mutation**: Notice the `!` in `surface!()`: The exclamation mark indicates mutation. So `sort(arr)` allocates new memory, and `sort!(arr)` sorts in place. So, for us to stack the 5 surfaces, we call `surface!()` and to allocate an empty plot we call `plot()`.

You can see how this makes scientific computing tasks a breeze.

### 4. Speed:

Julia is fast. Insanely fast. It compiles into the same LLVM backend as your favorite “low level” language, only with more distribution options than binaries and their compatibility nightmares.

![A plot showcasing benchmark times for several languages as compared to C. As ordered by average time, the fastest in C, rust, C#, Julia, go, swift, lua, fortran, scala, java, numba, javascript, python, R, octave](https://blog.ofdisorder.de/blogs/006-002.png) Plot generated from [Julia Microbenchmarks](https://github.com/JuliaLang/Microbenchmarks) in Plots.Jl

Julia remains the fastest *by far* for Matrix Operations, and is damn near C# and Rust in speed for most operations. And if it’s not fast enough: You will find that Julia is almost infinitely optimizable. For example, look at this code:

```julia
function test(start::Int)
    su = 0
    for x_in in 1:50000
        t1 = cos(x_in .+ start) * ones(1, 20)
        t2 = sinh.(t1) * t1'
        t3 = (t2 ^ cos(x_in .+ start)) * sin(t2)
        su += t3[1]
    end
    display(su)
end

@time @eval test(67)
```

This runs for almost 0.035 seconds on my CPU. Let’s compare it with:

```julia
function test()
    su = 0
    for x_in in 1:50000
        t1 = cos(x_in .+ start) * ones(1, 20)
        t2 = sinh.(t1) * t1'
        t3 = (t2 ^ cos(x_in .+ start)) * sin(t2)
        su += t3[1]
    end
    display(su)
end

global start = 67
@time @eval test()
```

Which runs for nearly 0.055 seconds: 36% longer! Because the function uses `x_in .+ start`, Julia can’t tell what size the variable `start` is, and if we declare it outside the functional scope, Julia must deal with abstracts, so if we specify `start::Int`, it cuts down allocations from 1.75M to 1.15M (which are mostly heap allocations!) and speeds up our program significantly.

Now, If you run this program with `julia test.jl`, you might notice a much longer time, with something like: `99.89% compilation time`. This is fixable with perhaps my favorite feature of Julia: Precompilation. Just convert your script into a module, and wrap the function in a `@compile_workload begin ... end`, and the code gets precompiled the next time it’s imported.

But what if you don’t need a module? If you just have a script that you need to call every now and then, you may use the Julia REPL. Just type `Julia` into your terminal and import the script!

```bash
duck@Artemis:~$ julia
               _
   _       _ _(_)_     |  Documentation: https://docs.julialang.org
  (_)     | (_) (_)    |
   _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 1.13.6 (2026-12-28)
 _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org release
|__/                   |

julia> include("./My_test_script.jl")
julia> @time @eval test()
# 8.7 seconds, 99.97% compilation time!
julia> @time @eval test()
# 0.055 seconds, 0 compilation time!
```

 *Update: I have been informed there’s a simple way if you really need a binary: [JuliaC](https://github.com/JuliaLang/JuliaC.jl)*

But what if your script is *still* too slow? Well, my friend, you won’t believe what the next strength of Julia is.

### 5. Parallelism:

Parallelism in Julia is stupidly simple. Remember our test code from earlier. Here’s all you need to do to run it on all of your cores in parallel:

```julia
function test(start::Int)
    su = zeros(50000)
    Threads.@threads for x_in in 1:50000
        t1 = cos(x_in .+ start) * ones(1, 20)
        t2 = sinh.(t1) * t1'
        t3 = (t2 ^ cos(x_in .+ start)) * sin(t2)
        su[x_in] = t3[1]
    end
    display(sum(su))
end

@time @eval test(67)
```

This code runs in just 0.01 seconds - Even though we have introduced an expensive `Vector{Float32}` to avoid race conditions. Using `Threads.@threads` makes any loop cleanly split up parallel tasks, without the need for piles of asynchronous code.

Note that you need to specify `julia -t auto` (for both REPL and running the script) to make all your cores available to Julia, whereas python parallelism only natively supports a single core. This is amazing for splitting up heavy loops that run a small number of times.

But what if you need to split a lightweight loop that needs to run a lot? Well, what a perfect case for GPU parallelism, another thing Julia exceeds at!

```julia
using CUDA

function test(su::CuDeviceVector{Float64}, start::Int, n::Int)
    x_in = (blockIdx().x - 1) * blockDim().x + threadIdx().x
    if (x_in <= n)
        c = cos(Float64(x_in + start))
        t2 = 20.0 * sinh(c) * c
        t3 = (t2 ^ c) * sin(t2)
        su[x_in] = t3
    end
    return nothing
end

function test_cuda(start::Int)
    n = 50_000
    su = CUDA.zeros(Float64, n)
    @cuda threads=256 blocks=196 test(su, start, n)
    CUDA.synchronize()
    display(sum(su))
end

@time @eval test_cuda(67)
```

This code runs in 0.002 seconds: Although, admittedly, it is a lot simpler (while being mathematically equivalent). This is because GPU parallelism in Julia is fussy with linear algebra, and GPU kernels are fussy with memory allocation in general. This is why this test needs its own helper function.

I won’t pretend to understand CUDA kernels, but they are extremely useful for breezing through large loops. Intuitive parallelism makes Julia an incredible powerhouse for compute tasks.

### 6. Inline Julia:

Recently, a friend of mine wrote an [interesting post about awk.](https://drewsh.com/going-awk-ward) While talking to them about the post, I discovered I don’t really use linux commands as often as I’d like, because I’ve developed a habit of using inline Julia in bash.

For example, for loading a csv, with labelled headers, and looking up a particular entry, I can just use:

```bash
duck@Artemis:~$ julia -e "using CSV, DataFrames, Statistics;
    df = CSV.read(ARGS[1], DataFrame);
    display(df[df.Name .== ARGS[2], :SP_Attack]);
    display(mean(df.SP_Attack))" \
    "./Pokedex.csv" "Litwick"
65
72.985
```

The above code reads the CSV, converts the column headers into column names, finds the SP\_Attack of Litwick and displays the average SP\_Attack. Inline Julia, denoted by the `-e` or `-E` option, treats `;` as a line break, allowing you to write and pass full Julia code as an argument. `julia -e <expression>` runs the expression, while `julia -E <expression>` returns the result too.

This allows you to pipe the result of Julia into further bash commands, or compact entire scripts into one line commands. Here’s an example:

```bash
duck@Artemis:~$ julia -E "using CSV, DataFrames;
    df = CSV.read(ARGS[1], DataFrame);
    Ls = occursin.(Regex(ARGS[2]), df.Name) .&& (1 .- occursin.(Regex(ARGS[3]), df.Name));
    return Matrix(df[Bool.(Ls), :])" \
    "./Pokedex.csv" "L." " L." | tee "./Ls.txt"
```

One caveat to note here - because the expression is passed as a string, it is not possible to pass another string inside the expression. This is where we use *CLI arguments* instead. Here, I have passed both regex arguments and the file name as CLI arguments, but you can also pipe them into the CLI if you’d prefer.

Much like C or CPP, Julia parses all inline arguments as strings, and `argc` can be seen by `size(ARGS, 1)`. This is incredibly useful if you plan on reusing a script without precompiling its module again (Although, Julia is much faster if everything is treated as a reusable function!)

### 7. Workflow:

The Julia community maintains support for most major editors, (including tools to add your own!), has a rich integration with jupyter notebooks using [IJulia.](https://github.com/JuliaLang/IJulia.jl) I’ve already mentioned the Julia REPL and how useful it can be.

But, in my opinion, the major difference between Julia and other languages is just how useful the stacktrace is. We all make errors, and the stacktrace will present you with the full diagnostic path. Admittedly, it does get too long sometimes, but other times it saves me from hours of debugging.

```bash
duck@Artemis:~$ julia -E "mean(1:2500)"
ERROR: UndefVarError: `mean` not defined in `Main`
Suggestion: check for spelling errors or missing imports.
Stacktrace:
 [1] top-level scope
   @ none:1
 [2] eval(m::Module, e::Any)
   @ Core .\boot.jl:489
 [3] exec_options(opts::Base.JLOptions)
   @ Base .\client.jl:310
 [4] _start()
   @ Base .\client.jl:577
duck@Artemis:~$  julia -E "using Statistics; mean(1:2500)"
1250.5
```

The other thing to note about the workflow is just how rich the language is. You can often compact the code to a fraction of its size without impacting the functionality or speed, and most features you’d need are in the standard library. In particular, broadcasting helps avoid nested loop hell and is borderline invisible unless you’re familiar with the language. Every time I use the language, I learn something new about it.

Of course, this doesn’t mean the barrier to entry is high: far from it. Most crappy code you write will likely compile. The syntax is simple and clean, and the [documentation](https://docs.julialang.org/en/v1/) is amazing: for both Julia and its libraries.

So, what are you waiting for! [Try Julia out!](https://docs.julialang.org/en/v1/manual/getting-started/)

* * *

If you liked this post, consider moving [away from python.](https://gist.github.com/RobertAKARobin/a1cba47d62c009a378121398cc5477ea)
