@AGENTS.md

# Heavy runs take turns

Several chats share this Mac, and too many test runs at once can freeze it. Put `heavy`
in front of every heavy command, and run it in the background:

    heavy -n 'policy suite' ./run-tests.sh

- Heavy: it starts a cluster or containers, runs a scanner, a browser, a fuzz round or a
  whole test suite, builds an image, or keeps more than four cores busy for over two
  minutes.
- Two such runs go at once on the whole Mac, or three while `heavy` finds room for a
  third; the rest wait, in order of arrival. Each of yours counts. Told to run slow
  parts at the same time, give each heavy part its own `heavy`; inside one turn, heavy
  parts go one after the other.
- `heavy --alone` takes all turns, so that no other heavy run goes beside it. Whoever
  comes later waits until it has ended: a few a day, ten minutes at most, and only for a
  run that a second one beside it would spoil (it measures time, or needs most of the
  Mac's cores or of Docker's memory), not for one that is just long or important:
  `heavy --alone -n timing timeout 600 ./timing.sh`. Inside it, two heavy parts at the
  same time are the most.
- What a command leaves running, such as a cluster, does not count: create it, test it
  and delete it in one script where you can.
- Cut a run of more than 15 minutes into parts, so that others get a turn in between.
- `heavy` covers one command. A line with `&&`, `;` or `|` goes into a script or,
  quoted, after `heavy bash -c`; variables and `cd` go in front of `heavy`; a time limit
  goes after it, or the waiting eats it: `heavy timeout 600 ./run-tests.sh`.
- A heavy run cannot start a program, "Resource temporarily unavailable": one of these
  runs, maybe yours, starts processes without end and has reached the limit that `heavy`
  sets. Stop it if it is yours; if not, tell the user.
- Exit code 75: no turn came free for two hours, and nothing was run. `heavy --status`
  shows what has the turns; tell the user. Never run it without `heavy` instead, and
  never stop another chat's run.
