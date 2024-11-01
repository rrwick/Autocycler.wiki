* Linear sequences can be challenging for Autocycler to resolve automatically, and may require manual intervention.
* Different type of ends: blunt and hairpin.
* Hairpin ends can confuse assemblers leading to overlap. [[Autocycler trim]] looks for this.
* Related to that, sometimes assemblers just do very poorly with linear sequences! This is a problem for Autocycler, because Autocycler assumes that at some some (but ideally most) of the input assemblies are mostly correct. If most-to-all of the input assemblies have major problems (e.g. truncating the ends of a linear sequence), then Autocycler won't be able to home in on a correct consensus sequence.
* Some linear bacterial chromosomes have very long terminal inverted repeats (TIRs) which can make complete assembly difficult.
* If your linear sequence has hairpin ends, you should be careful with quality-based read filtering.
  * The part of the read which extends past the hairpin may be lower quality, dragging down the average read quality.
  * So if you aggressively filter with Filtlong (which prefers reads with a higher average quality), you may deplete reads which span the hairpin, i.e. reads which reach the end of the sequence.
  * Thanks to Nemanja Kuzmanovic for figuring this one out!
* For hairpin ends, longer contigs (i.e. wrapping over the hairpin) are better, because they will allow [[Autocycler trim]] to trim the sequence at the right place.