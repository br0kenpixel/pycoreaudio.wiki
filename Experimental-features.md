1. Get audio I/O devices:
```
>>> CoreAudio.getDevices()
({'inputs': 1,
  'isMicrophone': True,
  'isSpeaker': False,
  'name': 'RB-M300B',
  'outputs': 0},
 {'inputs': 0,
  'isMicrophone': False,
  'isSpeaker': True,
  'name': 'RB-M300B',
  'outputs': 1},
 {'inputs': 1,
  'isMicrophone': True,
  'isSpeaker': False,
  'name': 'MacBook Pro Microphone',
  'outputs': 0},
 {'inputs': 0,
  'isMicrophone': False,
  'isSpeaker': True,
  'name': 'MacBook Pro Speakers',
  'outputs': 1},
 {'inputs': 1,
  'isMicrophone': True,
  'isSpeaker': True,
  'name': 'Microsoft Teams Audio',
  'outputs': 1})
```

2. Get name of default audio output device:
```
>>> CoreAudio.getCurrentDevice()
RB-M300B
```

3. Get amount of audio devices:
```
>>> CoreAudio.getDeviceCount()
5
```
_Note: This is faster than `len(CoreAudio.getDevices().keys())`_

4. Get valid channel numbers for the default audio output device:
```
>>> CoreAudio.getValidChannels()
(1, 2)
```