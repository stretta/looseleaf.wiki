Ableton's pitches: dict output is my best friend now. Easiest to describe this from the note event up. The best way to describe all the attributes of a single note event would be a simple dict where everything is self-labeled. 
<code>
`"pitch" : 51,`
`"start_time" : 1.5,`
`"duration" : 4.25,`
`"velocity" : 105.0,`
`"mute" : 0,`
`"probability" : 1.0,`
`"velocity_deviation" : 0.0,`
`"release_velocity" : 64.0`</code>

You might have an arbitrary number of these within a time range selection, so we will make an array of our individual event dicts. 

This array, we're going to store inside a dict. There is some time range information that we'll put in another key, so this array will be stored at the key notes:

That's it. a collection of dicts inside an array inside a dict.
<code>
{
	"notes" : [ 		{
			"note_id" : 14103,
			"pitch" : 51,
			"start_time" : 1.5,
			"duration" : 4.25,
			"velocity" : 105.0,
			"mute" : 0,
			"probability" : 1.0,
			"velocity_deviation" : 0.0,
			"release_velocity" : 64.0
		}
, 		{
			"note_id" : 14110,
			"pitch" : 55,
			"start_time" : 7.0,
			"duration" : 2.5,
			"velocity" : 105.0,
			"mute" : 0,
			"probability" : 1.0,
			"velocity_deviation" : 0.0,
			"release_velocity" : 64.0
		}
, 		{
			"note_id" : 14111,
			"pitch" : 61,
			"start_time" : 12.0,
			"duration" : 6.25,
			"velocity" : 106.0,
			"mute" : 0,
			"probability" : 1.0,
			"velocity_deviation" : 0.0,
			"release_velocity" : 64.0
		}
 ]
}
</code>