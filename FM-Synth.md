# `MOD` to `PIT` (pitch)
The freely assignable `MOD` 1-4 parameters can be assigned to `PIT` (pitch) to create chords or note shapes. It works particularly well for algorithms 07 and 0B as described below.
 
Note that offsetting the `MOD` above 0 will allows for negative offsets (i.e. `FF-80` for negative values from -1 through -80). `0C` (12) is a particularly intuitive value here, as this is an octave, making it easy to compensate using lower note values (by dropping an octave) or ratios (by dividing by 2).

## Algorithm 07
Algorithm 07 (`[A > B] + [C > D]`) has 2 parallel 2-operator pairs. 

### 2-note shapes with modulator/operator pairs
Coupled with the `PIT` destination for `MOD`, this algorithm can create 2-note shapes where each modulator/operator pair follows the same pitch.

- Set the same `MOD` source (1-4) to the `PIT` destination for both `A` and `B` 
- Set the same `MOD` source (1-4) to the `PIT` destination for both `C` and `D` - but probably a different `MOD` source from that of `A` and `B`.
- Use the `FMx` command where `x` = the mod source set for `AB` or `CD` to set the note offset.


## Algorithm 0B
Algorithm 0B (`A + B + C + D`) has 4 parallel single operators. Unlike other algorithms, there are no modulators; however, feedback can still be used for self-modulation and timbral movement.

### 4-note shapes with single operators
Coupled with the `PIT` destination for `MOD`, this algorithm can create 4-note chords. Set `MOD` sources (1-4) to `PIT` destinations as desired, and those operators will follow.
