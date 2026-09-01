# Fret Buttons

Some observations on making my own fret buttons...

## Using Keyswitches

Using keyswitches (in my case hall effect/magnetic switches)...

- Full keystroke length felt way too big/long on neck buttons - depth of holding the button was too far into the neck, meant unable to slide between buttons with a finger smoothly, and all in all didn't feel great. Adjusted depth you could push the button so only part the press was needed - much nicer.
- Want the fret buttons to be standing out high enough + only go down enough that when pressed you can easily slide between buttons, and no ridges between buttons get in the way.
- Partial keystroke length does have the side effect if the inputs are analog in reducing the analog range you can use.
- Magnetic hall effect switches worked very well for the above, also enabling tunable sensitivity on fret button inputs.

## Button surfaces

- To get a super smooth button surface I 3D printed my own custom buttons (so they were transparent to allow LED light through) but the top edges were sanded smooth and then had a layer of resin (UV cured for speed) put on top. This made them really smooth and shiny! However, initial observations were that the smooth epoxy was very slightly more grippy on finger tips than ideal for sliding fingers around.

## String bending

Experiments in introducing the ability to 'string bend' - or otherwise known as wobble the whammy bar by flexing the neck button a bit like you are bending a string...

- Analog input switches means varying the pressure while pressed leads to a varying signal which can be mapped to the wobble bar. Worked but with the following issues...
  - Big nice physical analog input range meant lots of nice movement possible to whammy...
  - ...but too much movement for switches to be effective for gameplay and sliding fingers around
  - Small movement means very little physical space to be able to whammy with the button remembering that there must be a release point so the input is no longer pressed
  - You may not want whammy to be engaged until you mean for it to happen. Most successful here by having the button move to a whammy initiation release point (before button disengages) where more pressure then engages the whammy. I.e. push button on, half release and re-push to engage the whammy without ever releasing the button.
  - All in all too much fine motor control needed
- Magnetic hall effect switches worked very well for the above, also enabling tunable sensitivity on fret button inputs.

Future - may re-attempt using pressure sensitive switches (e.g. using Velostat)