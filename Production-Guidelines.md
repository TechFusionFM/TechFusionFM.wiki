### Editing
1. Make sure all the recorded tracks have their own separate files (make backup to prevent loss of the original file incase anything fails during the editing process).
1. Edit.
1. Export all tracks as separate files name them following the `{episide}-{guest}-Cut` format, for example `43-Jerry-cut`.

### Audacity
1. Import all tracks into Audacity，listen to make sure the tracks are synced-up.
1. Navigate to Effect -> Compressor, use the default settigns below to compress the audio.  
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148319612_Screen+Shot+2017-08-03+at+1.45.49+PM.png)

1. Select a piece of audio that has no one talking, as the ambient noise sample.
1. Navigate to Effect -> Noise Reduction, click on “Get Noise Profile”.
1. Navigate to Effect -> Noise Reduction，set the reduction parameters as follow :
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148347603_Screen+Shot+2017-08-03+at+1.49.31+PM.png)

1. Click on Preview， turn up the volume to the maximum acceptable level, examine the noise level
    1. If the noise is still obvious，set Noise reduction (dB) slightly higher, best not to exceed 10 dB. If applicable set the Sensitivity slightly higher, best not to exceed 6.0.
    1. If the voice sound muffled (lack of air), set Noise reduction (dB) slightly lower, best not to fall below 3dB. If applicable set the Sensitivity slightly lower， best not to fall below 1.0.

    1. If the volume is very low，set Noise reduction (dB) slightly lower, best not to fall below 3dB.
    1. If it sounds okay, click on OK.
1. Listen to other parts of the recording, if the above problem exists elsewhere. Tweak the parameters above to your taste.
1. Navigate to Effect -> Truncate Silence, set the parameter as follow: ￼
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148343844_Screen+Shot+2017-08-03+at+1.58.10+PM.png)

1. Click on Preview， examine the audio
    1. If the pauses sounds very short, turn up Truncate to 0.4 to 0.6 seconds.
    1. If some parts of the quiter recording was truncated, set Level lower, -30dB to -40dB would be an ideal range.
    1. If there's very little truncation，set Level higher，again -30dB to -40dB would be an ideal range.
    1. If it sounds okay, click on OK.
1. Listen to other parts of the recording, if the above problem exists elsewhere. Tweak the parameters above to your taste.
1. Navigate to File -> Export Multiple，set the file to AIFF (or else if you dont want to preserve the lossless audio), click on Export.

### Logic Pro X or Garageband
1. Import the files into Logic Pro X or Garageband, import the theme music and adjust into position.
1. Click on Automation button from the toolbar, turn up the audio tracks and fade in/out the theme music. 
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148393569_Screen+Shot+2017-08-03+at+2.06.06+PM.png)
   1. If the compression feels very light, set it heavier using the built in plugin or use the Compressed Voice preset in Logic Pro X, make sure not to use any Echo/Delay/Ambience/Reverb or any other spacial or time-based effects.
1. Export the audio as 64 kbps, compare the volume with popular podcasts, adjust accordingly.
1. Use Podcast Chapters (Mac App Store) to modify mp3 meta data.


### QnA:

Q: Why 64 kbps?
A: Human Voice has a very limited range, with compression and the nature of human voice, the bit rate does not need to be very high, 128kbps would be very-very high quality and it might have a negative affect on podcast distribution (long download time). 

Q: Why compare it with other podcasts?
A: 
1. Some podcast players have voice boost functionalities that may boost your podcast to digital distrotion, and these app developers uses popular podcasts as samples, if yours sounds different it might affect the listerning experience.
1. Some podcast players truncates silence and your podcast might get extra-truncated and loosing meaningful content and natural pauses.
1. Some people play their podcast in the car or using a bluetooth speaker, if yours is too quite, turning up the volume might blow their speaker or damage their hearing if a call comes in and the ringer was on.  
