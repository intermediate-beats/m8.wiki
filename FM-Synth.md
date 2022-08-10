# Algorithm 07
Algorithm 07 (`[A > B] + [C > D]`) has 2 parallel 2-operator pairs. 

## 2-note shapes with modulator/operator pairs
Coupled with the `PIT` destination for `MOD`, this algorithm for 2-note shapes where each modulator/operator pair follows the same pitch.

- Set the same `MOD` source (1-4) to the `PIT` destination for both `A` and `B` 
- Set the same `MOD` source (1-4) to the `PIT` destination for both `C` and `D` - but probably a different `MOD` source from that of `A` and `B`.
- Use the `FMx` command where `x` = the mod source set for `AB` or `CD` to set the note offset.

Note that offsetting the `MOD` above 0 will allows for negative offsets (i.e. `FF-80` for -1 - -80). `0C` (12) is an intuitive value as this is an octave, and it is then easy to compensate using lower note values or ratios.

# Algorithm 0B
## 4-note shapes with single operators
Coupled with the `PIT` destination for `MOD`, this algorithm for 4-note chords.
