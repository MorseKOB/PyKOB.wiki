# Morse playback

Here are some things that need to be considered when playing back a series of code sequences, either live over the internet or recorded in a file.

## Buffering

Consider the case where a T is sent, followed by an H. At 24 wpm, the code sequences would look like this:

```
(-150, 150)
(-150, 50, -50, 50, -50, 50, -50, 50)
```

If the T is played back as soon as it is received, by the time the code sequence for the H is received, 250 ms will have passed (the total duration of the H code sequence minus the 150 ms of the dash in the T). But the delay before the H is supposed to be only 150 ms. So the gap between the T and the H, as played back will be 250 ms instead of 150 ms, a tenth of a second too long.

To get around this problem, the receiver should buffer the incoming Morse before playing it. The amount of buffering should allow for the worst case, which is an E (one dot length) followed by a J (11 dot lengths)—the difference being 10 dot lengths. At 20 wpm, say, the receiver should wait 600 ms (10 dot lengths) before playing the first character received. That ensures that there will never be any jitter if a short character is followed by a long character.

## Break

A problem with buffering arises when a remote user first opens the key. You want the local sounder to respond immediately, not delayed by half a second or more. Otherwise, two stations might try to send at almost the same time. With neither operator being aware that the other has opened their key, an awkward collision might result. The most common scenario for this situation is when a third operator wants to break into a conversation between the transmissions of two other operators.

## Change in senders

When one operator stops sending and another starts a new transmission, there's a discontinuity in the code sequences. The first code sequence from the second station will start with a large negative number, reflecting the time since the second operator last sent something. In playing back this code sequence, the large delay should be ignored. 

## Long dashes

