### In preparation for the experimental session
# Preparing to run the task
*_Before the participant arrives_*

Prepare task computer and PsychoPy
> Switch on the computer. Turn computer volume up to 100%. Launch PsychoPy. Close the Builder and Coder windows. In the Runner window, press the blue cross to load the task file 's_hdt.py'. 

> NOTE: *_This task is coded to be integrated into the Em-Body toolkit where saving and Participant ID labelling is automatic (to be released soon - stay tuned!). Prior to this release, the task uploaded here will run as a stand alone, but you will need to set the participant ID and directory to save your files in manually. To do this, go to LINE 376 of s_hdt.py and edit the 'Participant ID' in the 'data_to_write' dictionary, as well as the 'directory' variable._*

*_When the participant has arrived_*

Attach psychophysiology recording equipment
> Position and attach electrocardiography (ECG) electrodes. In our study, ECG electrodes were placed in a modified lead III configuration, with two electrodes placed under the left and right infraclavicular fossa (just below the clavicle), and the ground electrode placed on the subject’s lower left back. 

Prepare/Adjust the participants seated position
> Make participants were sat upright, with legs uncrossed and arms rested lightly on the desk or arms of the chair. Check the participant is sitting in a position where they can reach the mouse without having to move. 

Psychophysiology recording
> Run the code, start recording and check the quality of the signal. Set the threshold for the peak detection within Spike to detect only the peak of the ECG trace (when the code is running, short vertical lines will appear for each peak detected in channel 7 (not shown), and the tones will play when 0.01 is shown in DigiMark channel)
<img width="1077" height="174" alt="image" src="https://github.com/user-attachments/assets/9757c295-7c5b-4537-ba6d-519f144392c1" />

***

# Running the task: 
Select the task from the PsychoPy Runner window and press PLAY.

Read the instructions on the screen. Make sure you have control of the keyboard, and are clicking through yourself (i.e. do not let the participant press enter).
### Instructions: 
> In this task, we are interested in how well you can detect your heartbeats without manually feeling your pulse. The computer will listen to 20 heartbeats at a time, and it will play a beep out loud on every second heartbeat, so it will skip a heartbeat, and you will hear 10 beeps. It either plays the beep at the same time as your heartbeat, slightly before, or slightly after. Your task is to find out whether the beeps you hear happen before, at the same time, or after your heartbeat

> *_Press ENTER go to next instruction page._*

> You will first see the heart on the screen which means the beeps are about to start. If you'd like to close your eyes, you can use the heart as a sign to do that. Once the beeps have finished, please tell me whether you think the beeps were “before”, “at the same time”, or “after” your heartbeat. Then, please tell me how confident you are in your decision on a scale from 0 (total Guess) to 100 (Certain).
 
> *_Press ENTER go to next instruction page._*

> The whole task takes about 30 minutes and you will be offered short breaks throughout. We will now do a practice trial, so you can hear some beeps and practice how to respond.

> *_Make sure you and the participant are both sat still and not about to talk._*
> *_Press ENTER to start the training._*

> If participants take a very long time to respond, you could say "I notice you were taking a while to make your decision. That's ok, but please try to respond quite quickly based on your best guess. Remember, if you have no idea you can always tell us it was a guess on the scale afterwards."

> It is very important that you stay as still as possible during the task, especially when the beeps are playing. If there is too much movement, the task won’t work and we may have to restart. We will have a couple of breaks throughout where you can shuffle and get comfortable if necessary, but, again, please stay as still as possible for the rest of the time. Remember, if you don’t know the answer, just give it your best guess. 
Do you have any questions before we begin? 

> *_Press ENTER to start the task._*

> After the beeps have played, ask the participant for their response: "Do you think the beeps were before, at the same time or after your heartbeat?" Click on the button. "And how confident are you from 0 to 100?" Enter their response. In our study, reponses were recorded by the experimenter, minimizing exteroceptive demands for the participant, and enabling them to remain with their eyes closed for the duration of the task if desired. It is possible the the participant can enter the responses themselves.

Progress through the task, as directed on the screen. 

### Output
Running the task should generate in the specified directory: 
- s_hdt.log
- sub-###_s_hdt.tsv

