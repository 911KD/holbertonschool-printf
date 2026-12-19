# Our printf Writes One Byte at a Time: What the AI Said and What I Found

For this project I asked an AI to review one part of our printf. Then I tested
what it said myself, to see which claims were true and which were not.

## Which code I looked at

I looked at the printf my teammate Jory and I wrote, on the `main` branch at
commit `9aebc76`. I did not change the code. I did all my tests in a separate
folder.

Our project has 4 files:

- `main.h` has the prototypes.
- `_printf.c` reads the format string letter by letter. It knows `%c`, `%s`,
  `%%`, `%d` and `%i`.
- `output.c` has the functions that print: `print_char`, `print_string` and
  `print_int`.
- `test/main.c` has 8 tests that check what `_printf` returns.

This is how the functions call each other:

```
_printf()  ──►  print_string() / print_int()  ──►  print_char()  ──►  write(1, &ch, 1)
```

Rules we had to follow: we can only use `write` to print, we read the
arguments with `<stdarg.h>`, we compile with
`-std=gnu89 -Wall -Werror -Wextra -pedantic`, and the code follows Betty style.

## My part: Output Buffering & Write Optimization

The whole job of printf is to print, so the way it prints matters. Every call
to `write` is a system call. The program has to stop and ask the kernel to do
the work, and that is much slower than putting a byte in an array.

I chose this part because I wrote `output.c`. Everything our printf prints goes
through this one line:

```c
if (write(STDOUT_FILENO, &ch, 1) != 1)
```

I talk about the other parts of the code (parsing and `va_list`) only briefly.

## What the AI said

I gave the AI `output.c`, `_printf.c` and `main.h` and asked it to review how
we print. It said 9 things:

1. We call `write` once for every byte.
2. We are about 57 to 71 times slower than the real `printf`.
3. `print_int` and `print_string` already have the text in memory, but they
   still print it one byte at a time.
4. The project has an advanced task that asks for a buffer of 1024 characters,
   and we don't have one.
5. If there is an error in the middle, part of the text is already printed.
6. If two processes print at the same time, their letters can get mixed.
7. A good thing: only `print_char` calls `write`, so a buffer only needs to be
   added in one place.
8. It suggested a 1024-byte buffer that gets written out at the end of each
   `_printf` call.
9. If a signal interrupts `write` (`EINTR`), we treat it as an error and don't try again.

## Testing each claim

I didn't want to just believe the AI, so I wrote a small test for each claim.

### 1. One `write` per byte: true

`strace` was not installed, so I counted the `write` calls another way: I
wrapped `write` when linking, using `-Wl,--wrap=write`.
`_printf("Hi %s! %c%% %d\n", "Wafa", 'A', INT_MIN)` printed 24 bytes and
called `write` 24 times. A line of 31 bytes with `%s` called it 31 times.

### 2. 57 to 71 times slower: true, but the AI left something out

I printed 20,000 lines of `"Line %d: %s %c\n"` in three ways:

| How | Time |
| --- | --- |
| Our `_printf` (one `write` per byte) | 0.08 to 0.16 s |
| One `write` per call (the AI's idea) | 0.005 to 0.009 s |
| The real `printf` | 0.002 to 0.004 s |

The AI's number was right. But it never said how much faster its own idea
would be. I tested it: one `write` per call is about 17 to 20 times faster than
what we have. The real `printf` is still about 2 times faster, because it
keeps its buffer between calls and only writes every 4 KB or so. So the buffer
fixes most of the problem, but it won't make us as fast as the real `printf`.

### 3. The text is already in memory: true

`print_int` puts the digits in an array called `digits[]`, and then still calls
`print_char` for each digit. `print_string` could print the whole string with
one `write`. This is the easiest thing to fix.

### 4. The 1024 buffer task: true

The advanced task asks for a buffer of 1024 characters so we call `write` as
little as possible. We only did the main tasks, so we don't have it yet.

### 5. Part of the text gets printed before an error: true

`_printf("abc%")` printed `abc` and then returned `-1`. Once `abc` is on the
screen there is no way to take it back.

### 6. Mixed letters: true, and worse than the AI said

The AI said the letters "can" get mixed. I tested it with `fork`: one process
printed 2,000 lines of `a` and the other printed 2,000 lines of `b`, into a
pipe. **3,260 of the 4,000 lines were mixed**, like `aaaaaabaaaabababab...`.
So it is not rare. With our code it happens almost all the time.

The AI also didn't explain why a buffer fixes this. On Linux, if you `write`
4096 bytes or less to a pipe, it arrives in one piece. I checked the number with
`getconf PIPE_BUF /` and it said 4096. A 1024-byte buffer is smaller than that,
so every write stays together.

### 7. Only one function calls `write`: true

I think this is the best thing about our code. To add a buffer we only need to
change `output.c` and add one flush at the end of `_printf`. The part that
reads the format string doesn't change.

### 8. The buffer idea: good, but one reason is missing

Writing the buffer out at the end of every `_printf` call is the right choice,
but the AI didn't say why. If the buffer kept text between calls, like the real
`printf` does, our output could come out after text printed later with `write`
or on stderr. And if the program crashed or used `_exit`, the text still in the
buffer would be lost. Writing it at the end of each call avoids both problems.
We only lose the extra 2x speed.

The AI also compared a `static` buffer with a local one. I agree with it: a
local buffer is safer, but then every function needs a new parameter. For our
project a `static` buffer is fine, because we don't use threads or signals.

### 9. EINTR: true, but not important here

This only happens if the program sets up a signal handler without
`SA_RESTART`, and our program doesn't set up any signal handlers. With
one-byte writes, a half-done write can't happen either. I would put this last.
The AI listed it as if it was as important as the others.

## What the AI missed

- **Our tests can't catch any of this.** `test/main.c` only checks the return
  value. Even if `_printf` called `write` 1,000 times, all 8 tests would still
  pass. We need a test that counts `write` calls, like the one I made.
- **How much faster its idea is.** About 17 to 20 times, with a 2x gap to the
  real `printf` that stays.
- **Why a buffer stops the mixing.** Because of the 4096-byte pipe rule.

## My verdict

| Claim | What I think |
| --- | --- |
| 1. One `write` per byte | True, I tested it |
| 2. 57 to 71x slower | True, but it didn't say how much its fix helps |
| 3. Text already in memory | True |
| 4. No 1024 buffer | True |
| 5. Text printed before an error | True, I tested it |
| 6. Mixed letters | True, and worse: 82% of lines were mixed |
| 7. One function calls `write` | True, the best part of our code |
| 8. The buffer idea | Good, but missing a reason |
| 9. EINTR | Not important for our program |

The AI found the main problem and gave a good fix. But it made every point
sound equally important, it didn't test its own idea, and the EINTR point
matters much less than the rest. I only found this out by testing: counting the
`write` calls, timing three ways of printing, and the `fork` test. If I had just
copied the AI, I would have written "the letters can get mixed", when the real
answer is "82% of the lines get mixed".

## What I would fix first

1. Print whole strings and the whole `digits[]` array with one `write`. It is
   the smallest change and helps a lot.
2. Add a 1024-byte buffer in `output.c`. Write it out when it is full and at
   the end of every `_printf` call, and only count the bytes that were really written.
3. Add a test that counts `write` calls, so nobody breaks this later without noticing.
