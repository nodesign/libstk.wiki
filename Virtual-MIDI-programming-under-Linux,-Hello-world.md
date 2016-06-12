This is great tutorial about using virtual Midi ports under Linux : 

http://tldp.org/HOWTO/MIDI-HOWTO-10.html

Here is shortcut to go straight to the midi programming hello world

Create virtual midi device under Linux :

`modprobe snd-virmidi snd_index=1`

After that test if interface is present :

`root@minibian:~/stk/projects/examples# ./midiprobe`


