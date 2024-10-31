* Linear sequences can be challenging for Autocycler to resolve automatically, and may require manual intervention.
* Different type of ends: blunt and hairpin.
* Hairpin ends can confuse assemblers leading to overlap. [[Autocycler trim]] looks for this.
* Some linear bacterial chromosomes have very long terminal inverted repeats (TIRs) which can make complete assembly difficult.
* If your linear sequence has hairpin ends, you should be careful with quality-based read filtering.
  * The part of the read which extends past the hairpin may be lower quality, dragging down the average read quality.
  * So if you aggressively filter with Filtlong (which prefers reads with a higher average quality), you may deplete reads which span the hairpin, i.e. reads which reach the end of the sequence.
  * Thanks to Nemanja Kuzmanovic for figuring this one out!