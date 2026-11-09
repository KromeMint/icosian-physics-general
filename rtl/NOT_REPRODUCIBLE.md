# ⛔ THIS BRANCH IS NOT REPRODUCIBLE

The `.sv` on this branch was emitted from an **inline heredoc**, not from a committed
generator. There is no `gen_*.py` for it, so **nothing here can regenerate the module,
its vectors, or its testbench**.

That is the same exposure that lost `fib_lane_shift.sv` — which was synthesised *and
routed* from `/dev/shm`, never committed, and died with a reboot, leaving `orbit_engine.sv`
unable to elaborate for two days while its measurements were still being cited.

Every module on `main` has a generator that emits the RTL, its vectors **and** its
testbench from one source. These do not. They are kept as the record of a measured dead
end, and should be treated as evidence, not as buildable parts.
