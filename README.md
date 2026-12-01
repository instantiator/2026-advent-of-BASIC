# Advent of BASIC 2026

An optimistic attempt to solve [Advent of Code 2026](https://adventofcode.com/2026) using an emulated BBC Micro Computer.

The BBC's primary language and operating system is [BBC BASIC](https://www.bbcbasic.co.uk/bbcbasic/manual/bbc2.html) ([all keywords](https://www.bbcbasic.co.uk/bbcbasic/manual/bbc2.html#keywords)).

I'm using the [Owlet BBC BASIC editor](https://bbcmic.ro/) for now - although if the data grows by much for some of the later challenges I'll probably have to switch to something cleverer. BBC BASIC is pretty limited:

- It's interpreted on a 6502 process running at 2MHz (that's slow!)
- It can't handle large integers[^int-range]
- There's not a lot of memory available[^ram]

[^int-range]: Integer values supported by BBC BASIC run from `-2147483648` to `+2147483647`.
[^ram]: RAM is shared with the screen. In different modes, the screen consumes different amounts of memory. Mode 4 (medium resolution, 1-bit colour) leaves 18.5KB. Mode 7 (teletext) leaves 27.5KB. High colour graphics leave less for the program.

I created some tools in 2022 that may come in handy:

- `bignums/` - contains a stupid library that I wrote for working with very large numbers in BBC BASIC
- `beebjit/` - contains a docker file that launches [beebjit](https://github.com/scarybeasts/beebjit), a fast BBC Micro emulator

For now, you can copy/paste the code for each solution into the Owlet editor, and hit the run button to see it working...

## Solutions

<table>
<tr><th></th><th>Part 1</th><th>Part 2</th></tr>

<tr>
  <td>Day&nbsp;1</td>
  <td>
    <img alt="Part 1 solution: the 3 most frequent IDs are listed above a chart showing every ID as a bar, height set to its frequency. The chart wraps across 7 lines on the screen." src="./2026-12-01/day-1-part-1-solution.png" />
    <br/>
    Solution: <code>59343240</code> (~100s)
  </td>
  <td>
    <img alt="Part 2 solution: the 3 least frequent IDs are listed above a chart showing every ID as a bar, height set to its frequency. The chart wraps across 7 lines on the screen." src="./2026-12-01/day-1-part-2-solution.png" />
    <br/>
    Solution: <code>305154080</code> (~100s)
  </td>
</tr>

<tr>
  <td>Day&nbsp;2</td>
  <td>
  </td>
  <td>
  </td>
</tr>

</table>

## The Beeb

![BBC Micro](images/bbc-micro.png "A BBC Micro - black keyboard, a red row of function keys above, and creamy rectangular plastic casing")

The BBC Micro (affectionately known as the Beeb) was a personal computer first released by the BBC in 1981. Soon after, they appeared in every school. I was also released in 1981, and I have a bit of a soft spot for these old 8-bit machines.

My brother and I grew up writing little games and programs for them in BBC BASIC.
