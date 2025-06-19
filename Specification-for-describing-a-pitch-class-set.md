One thing you have to describe quite often with these tools is something that may be described as a pitch quantizer state. 

One way of thinking about this is that you have an on/off state for 12 chromatic pitches, or a 12-bit number. I call this the TTID for twelve tone id. An integer from 0-4095 describes every possible combination of pitches over an octave. As a single integer, this is a very compact form of this description, but it isn't the most user-friendly. There are times when list-based user interface may not be appropriate, or maybe you just have access to a number box - there are many applications where you might want to describe a set of pitches over an octave with a single integer. 

One form convenient for describing scales in a data file, would be to use pitch class as a list. Pitch class is a number from 0-11 describing C to B. A list of 0 2 4 5 7 9 11 describes the pitches within a c major diatonic scale (but without a root, this description is incomplete. This is just a collection of pitch class ids) This is useful for dicts, where you can say, hey, give me a c major scale, and it returns the appropriate list. I call this pc format for pitch class. This is also the same format that Albeton Live returns from scale:scale_intervals. This means you can use pctobin pctoks pctott to convert this information into other formats. 

Another way of describing the scale would be an actual list of 12 bits representing the on or off state of every pitch over an octave, starting at C. A list of 1 0 1 0 1 1 0 1 0 1 would describe the set of pitches that comprise a c major scale. This is useful for setting the state of various user interfaces. Simple list operations like rotation result in transposition. A list in this format can be used to 'mask' the data of another list through vector multiplication. 

There are several abstractions I use here that exist from [the hin repository](https://github.com/stretta/hin) to convert between thsse formats

bintott
bintopc
etc...

There is also one more that is user interface specific for creating messages for the kslider object. That is ks for kslider
