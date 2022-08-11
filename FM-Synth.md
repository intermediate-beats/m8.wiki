# `MOD` to `PIT` (pitch)
The freely assignable `MOD` 1-4 parameters can be assigned to `PIT` (pitch) to create chords or note shapes.
 
Note that offsetting the `MOD` above 0 will allows for negative offsets (i.e. `FF-80` for negative values from -1 through -80). `0C` (12) is a particularly intuitive value here, as this is an octave, making it easy to compensate using lower note values (by dropping an octave) or ratios (by dividing by 2).

## Algorithm 07 : `[A > B] + [C > D]`
2 parallel 2-operator pairs. 

### 2-note shapes with modulator/operator pairs
Coupled with the `PIT` destination for `MOD`, this algorithm can create 2-note shapes where each modulator/operator pair follows the same pitch.

- Set the same `MOD` source (1-4) to the `PIT` destination for both `A` and `B` 
- Set the same `MOD` source (1-4) to the `PIT` destination for both `C` and `D` - but probably a different `MOD` source from that of `A` and `B`.
- Use the `FMx` command where `x` = the mod source set for `AB` or `CD` to set the note offset.


## Algorithm 0B : `A + B + C + D`
4 parallel single operators. Unlike other algorithms, there are no modulators; however, feedback can still be used for self-modulation and timbral movement.

### 4-note shapes with single operators
Coupled with the `PIT` destination for `MOD`, this algorithm can create 4-note chords. Set `MOD` sources (1-4) to `PIT` destinations as desired, and those operators will follow.

## Algorithm 06: `[A > B > C] + [A > B > D]`

Similar to Algorithm 07 (produced two-pitch combinations), except `C` and `D` are modulated by the same 2-OP `A > B` combination. 

## Algorithms `08`, `09`, `0A`

`[A > B] + [A > C] + [A > D]`, `[A > B] + [A > C] + D`, `[A > B] + C + D`, 

Similar to `0B`, but only has 3 notes. Gives up a note for a modulator (`A`) used on all three, first two, or just the first voice.