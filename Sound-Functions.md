Sounds can be created using the FAZ class.

## create_sound
`create_sound(tag, sound_path, volume=100, pan=0.0)`

Creates a sound object
* `tag` - The name of the sound object (str)
* `sound_path` - The directory of the sound (str)
* `volume` - Volume of the sound (int, default 100)
* `pan` - Pan of the sound (float, default 0.0) (untested, may be buggy)

## play_sound
`play_sound(tag)`

Plays a sound object
* `tag` - The name of the sound object (str)

## pause_sound
`pause_sound(tag, toggle=None)`

Pauses/unpauses a sound
* `tag` - The name of the sound object (str)
* `toggle` - Pauses the sound if True, unpauses if falsee, will do opposite of the current status if None (bool, default None)

## stop_sound
`stop_sound(tag=None)`

Stops a sound
* `tag` - The name of the sound object, will stop every sound if None (str, default None)

## is_sound_playing
`is_sound_playing(tag)`

Returns True if a specific sound is currently playing
* `tag` - The name of the sound object (str)
