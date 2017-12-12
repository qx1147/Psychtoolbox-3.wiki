**Contents**<br/>
&emsp;[At a glance](#At-a-glance)<br/>
&emsp;[Keyboard function categories](#Keyboard-function-categories)<br/>
&emsp;&emsp;[Support functions](#Support-functions)<br/>
&emsp;&emsp;&emsp;[KbName()](#KbName)<br/>
&emsp;&emsp;&emsp;[ListenChar()](#ListenChar)<br/>
&emsp;&emsp;[KbCheck functions](#KbCheck-functions)<br/>
&emsp;&emsp;&emsp;[Example (KbCheck functions)](#Example-KbCheck-functions)<br/>
&emsp;&emsp;[KbQueue functions](#KbQueue-functions)<br/>
&emsp;&emsp;&emsp;[Example (KbQueue functions)](#Example-KbQueue-functions)<br/>
&emsp;&emsp;[KbEvent functions](#KbEvent-functions)<br/>
&emsp;&emsp;&emsp;[Example (KbQueue+KbEvent functions)](#Example-KbQueue-KbEvent-functions)<br/>
&emsp;[Mouse and keyboard devices](#Mouse-and-keyboard-devices)<br/>
&emsp;[Timing aspects](#Timing-aspects)<br/>


# At a glance
This is an overview of PTB's keyboard functions. More detailed information can be found in PTB's function-specific help.

There are basically two overarching groups of keyboard functions, the *GetChar* functions and the *KbXXX* functions. The *KbXXX* functions are based on PTB's *PsychHID* module, which can be used also directly and might serve as a fallback for solving specific problems. All of the *KbXXX* functions can be mingled in the same script irrespective of the group they belong to, but the event-based functions (*KbQueueXXX* and *KbEventXXX*) must usually not be mixed with the *GetChar* functions. The help of [`ListenChar()`](http://docs.psychtoolbox.org/ListenChar) provides more information about mixing different functions and how `ListenChar()` can help resolving respective issues.

In general, there are two issues to keep in mind when processing keyboard input: how to safely capture all relevant keyboard input and how to get accurate reaction times (where this is of concern). The different approaches described below differ in how straightforward the use of the according functions is and how well they perform with respect to these issues.<br/>
Moreover, the approaches can be either *state-based* (*KbCheck* functions) or *event-based* (*KbQueue*, *KbEvent*, and *GetChar* functions). *State-based* means that the script checks (*polls*) the keys for their current state (pressed or released), which needs to be done frequently enough for not missing any input. *Event-based* means that some lower-level process keeps track of key states while the script can do other things. The operating system (or *Psychtoolbox*) takes care of buffering input events until the script finds time to process them, and event data will then tell the script exactly which event has occurred (that is, which key changed to which state &ndash; *pressed* or *released*) and at which time.

# Keyboard function categories

## Support functions

### KbName()
[`KbName()`](http://docs.psychtoolbox.org/KbName) is used to translate back and forth between key names and indices. These indices refer to the lists of key states or timestamps which are returned by many *KbXXX* functions. `KbName()` can be rather slow, so using it within time-critical code sections is not recommended.<br/>
The name of a particular key can be found by just running `KbName()` from the MATLAB's command window and then pressing the key of interest.

### ListenChar()
[`ListenChar()`](http://docs.psychtoolbox.org/ListenChar) is a function you will hopefully never have to use. Nevertheless, it might be needed if *GetChar* functions are mingled with *KbXXX* functions or if keyboard input appears erroneously in MATLAB's editor or command window while running an experiment.

## KbCheck functions
[`KbCheck()`](http://docs.psychtoolbox.org/KbCheck), [`KbWait()`](http://docs.psychtoolbox.org/KbWait), [`KbStrokeWait()`](http://docs.psychtoolbox.org/KbStrokeWait), [`KbPressWait()`](http://docs.psychtoolbox.org/KbPressWait), [`KbReleaseWait()`](http://docs.psychtoolbox.org/KbReleaseWait): These functions are essentially state-based, meaning they capture keyboard states at the very moment the functions are called. They can be used without any further preparation and without any side-effects to other functions. The returned timestamps are basically the [`GetSecs()`](http://docs.psychtoolbox.org/GetSecs) times of when the functions returned to the script (except for the `KbStrokeWait()` function, see below). More importantly, any of the functions which is supposed to wait for some key change, does so in a "lazy" loop, meaning that the function takes a break of 5ms between subsequent keyboard polls. This reduces CPU load but also limits the timestamp accuracy.<br/>
Note that the "keyCode" return parameter, e.g. of [`KbCheck()`](http://docs.psychtoolbox.org/KbCheck), is not a single key code, as the name might suggest, but a list of key states &ndash; one state for each potential key &ndash;, each indicating whether the corresponding key is currently pressed or not. The list is indexed by key indices which can be retrieved from a key name by using [`KbName()`](http://docs.psychtoolbox.org/KbName).<br/>
[`KbStrokeWait()`](http://docs.psychtoolbox.org/KbStrokeWait) is special insofar as the returned timestamp is different from the time the function returns, because the function not only waits for a key press and then assigns the current time to the timestamp, but also waits for all keys to be released afterwards, before finally returning to the script.

*KbCheck* functions can be used whenever the scenario allows the script to actively check for keyboard input often enough so as to not miss any relevant keyboard events. It allows for accurate timestamps only if called in a tight loop in which the script keeps calling `KbCheck()` as fast as possible and without doing too much otherwise. Normally, however, such tight loops should be avoided as they keep the CPU unnecessarily busy. Note that all the *KbXXXWait* functions are basically just convenience functions which implement a lazy loop in which they keep calling `KbCheck()` until the function-specific condition is met.

### Example (KbCheck functions)
(for more example code, see [PsychDemos/KbDemo.m](https://github.com/Psychtoolbox-3/Psychtoolbox-3/blob/master/Psychtoolbox/PsychDemos/KbDemo.m))

5 trials are presented. In each trial there is a black square which briefly appears on the white screen. The keyboard response is collected with a response timeout of 5s. The script is sensitive to all keys, but only the cursor keys yield valid responses (see according messages in the command window once the example code has finished). The script can be aborted with the Escape key.
```matlab
try
  wnd = Screen('OpenWindow',0);
  ifi = 1/Screen('FrameRate',wnd);
  stimDuration = 10*ifi;
  %--- 'responseKeyIdx' is a vector of 4 indices into the "keyCode"-lists.
  responseKeyIdx = KbName({'left','right','up','down'});
  escapeKeyIdx = KbName('esc');
  %--- Trial loop.
  for trial=1:5
    %--- Start the trial only after all keys have been released.
    KbReleaseWait();
    %--- Inter-trial pause.
    pause(1);
    %--- Draw stimulus (here, just a black square).
    Screen('FillRect', wnd, 0, [500,500,600,600]);
    stimStartTi = Screen('Flip', wnd);
    %---Clear stimulus (done automagically here).
    %--- 'stimDuration' is assumed to be small enough for key presses not to occur 
    %    before the final Screen('Flip',…) is executed (any earlier key presses will 
    %    by classified as premature response, see below). 'stimDuration' should be rounded 
    %    to an integer multiple of 'ifi' {inter-frame-interval, basically 1.0/Screen('FrameRate',wnd)}.
    %    "-ifi/2" makes timing errors less likely.
    Screen('Flip', wnd, stimStartTi+stimDuration-ifi/2);
    %--- Wait for a key with a timeout of 5 seconds.
    %    KbWait also returns if a key is already pressed. And once any key is pressed (even if it is 
    %    none of the response keys), it does return immediately, without waiting for any keys to be released.
    [responseTi, keyStateList] = KbWait([], [], GetSecs()+5);
    %--- It is always a good idea to allow us to escape.
    if keyStateList(escapeKeyIdx)
      error('Escape key pressed.');
    end
    %--- Here, RT is defined as the response time relative to stimulus onset.
    RT = responseTi - stimStartTi;
    responseIdx = find( keyStateList(responseKeyIdx) );
    if RT<0.1 || isempty(responseIdx) || length(responseIdx)>1
      %--- Premature, no, or multiple response => invalid response.
      fprintf('Invalid response.\n');
    else
      %--- Valid response as far as the timing and the key is concerned.
      fprintf('Valid response (response=%u, RT=%u ms).\n',responseIdx, round(RT*1000));
    end
  end % next trial
  Screen('CloseAll');
  %--- Before ending the script, make sure that all keys are released, so
  %    no key presses "fall through" to the MATLAB's command window 
  %    or editor and mess things up there.
  KbReleaseWait();
catch
  %--- An error occurred: Emergency cleanup.
  Screen('CloseAll');
  KbReleaseWait();
  psychrethrow(psychlasterror);  
end
```

## KbQueue functions
[`KbQueueCreate()`](http://docs.psychtoolbox.org/KbQueueCreate), [`KbQueueStart()`](http://docs.psychtoolbox.org/KbQueueStart), [`KbQueueCheck()`](http://docs.psychtoolbox.org/KbQueueCheck), [`KbQueueStop()`](http://docs.psychtoolbox.org/KbQueueStop), [`KbQueueRelease()`](http://docs.psychtoolbox.org/KbQueueRelease), [`KbQueueWait()`](http://docs.psychtoolbox.org/KbQueueWait), [`KbQueueFlush()`](http://docs.psychtoolbox.org/KbQueueFlush): These functions are essentially event-based, meaning they allow the script to safely capture input events even if they occurred while the script was busy doing other stuff.<br/> 
> Side note: Don't be confused by the function naming. Both *KbQueueXXX* and *KbEventXXX* functions are *event-based*, but they are used differently. In PTB's documentation regarding these function, a distinction is made between "event queue" (associated with *KbQueue* functions), and "event buffer" (associated with *KbEvent* functions). This is somewhat misleading as, normally, "queue" implies kind of "rather many elements lined up in a row", whereas the interpretation of "buffer" can be this or that, going from a few elements possibly living side by side (as, e.g., with *frame buffers*) to many elements being somehow ordered (as, e.g., in a *FIFO buffer*). Nevertheless, in this context here, "queue" is associated with only a few events, whereas "buffer" is associated with many events, as will become clearer in the following.

After the keyboard event queuing has been initialized and started, events can be retrieved with [`KbQueueCheck()`](http://docs.psychtoolbox.org/KbQueueCheck), which also resets the queue before the function returns to the script. This automatic resetting makes `KbQueueCheck()` return only events which occurred since the last call to `KbQueueCheck()`. Moreover, `KbQueueCheck()` is somewhat forgetful about events in that it only remembers the first and the last event since its last call, while forgetting potential events in between. However, it does so separately for *press* and *release* events and for different keys, which basically allows the script to register still up to 2 press and 2 release events per key, separately for each potential key.<br/>
Note that [`KbQueueCheck()`](http://docs.psychtoolbox.org/KbQueueCheck) does not return single key codes. Instead, it returns four lists of timestamps for all potential keys, where a timestamp of value 0 codes for "no event". These lists are indexed in the same way as the "keyCode" lists returned by the *KbCheck* functions, so [`KbName()`](http://docs.psychtoolbox.org/KbName) can be used for the index&harr;name translation.<br/> 
Importantly, the returned timestamps are pretty accurate because they have been assigned directly by the PTB background process which is responsible for handling keyboard events. How these timestamps compare, in terms of accuracy, to those of [`KbCheck()`](http://docs.psychtoolbox.org/KbCheck) (being called in a tight loop) might depend on the operating system. Anyway, `KbQueueCheck()` is supposed to be the more robust method, even though `KbCheck()` might provide, under some special circumstances, the more accurate timestamps.<br/>
Along with initializing and starting the keyboard event queuing, also a keyboard event buffer is set up (see *KbEvent* group below), which has the negative side-effect of the *KbEvent* buffer running full (after a few thousands of events), unless the script uses this buffer or calls [`KbQueueStop()`](http://docs.psychtoolbox.org/KbQueueStop) or [`KbQueueRelease()`](http://docs.psychtoolbox.org/KbQueueRelease) in time. A buffer overrun is harmless but causes annoying warning messages in MATLAB's command window, even after the script has long finished.

*KbQueue* functions are useful whenever either accurate timestamps are needed and/or when it is too cumbersome or even impossible to actively check for keyboard input often enough for not risking the loss of input events. The latter is often true with animated stimuli where the subject is allowed to respond while the animation is still going on.

### Example (KbQueue functions)
(for more example code, see [PsychDemos/KbQueueDemo.m](https://github.com/Psychtoolbox-3/Psychtoolbox-3/blob/master/Psychtoolbox/PsychDemos/KbQueueDemo.m))

5 trials are presented.  In each trial, there is a black square which moves from the upper left corner while becoming bigger. The response may already be given while the stimulus is still moving, but has to be given 5s latest after the stimulus disappeared. The script is sensitive to all keys but only the cursor keys yield valid responses (see according messages in the command window once the example code has finished). The script can be aborted with the Escape key.

```matlab
try
  wnd = Screen('OpenWindow',0);
  ifi = 1/Screen('FrameRate',wnd);
  stimFrameDuration = 5*ifi;
  nStimFrames = 30;
  %--- 'responseKeyIdx' is a vector of 4 indices into the "keyCode"-lists.
  responseKeyIdx = KbName({'left','right','up','down'});
  escapeKeyIdx = KbName('esc');
  %--- Get the KbQueue up and running.
  KbQueueCreate();
  KbQueueStart();
  %--- Trial loop.
  for trial=1:5
    KbReleaseWait();
    %--- Inter-trial-pause.
    pause(1);
    %--- Instead of calling KbQueueFlush(), we could also call KbQueueCheck(), 
    %    because KbQueueCheck() also resets the queue, like KbQueueFlush() does.
    KbQueueFlush();
    %--- Prevent the event buffer from overflowing (important for long experiments
    %    with many key events). If we had called KbQueueFlush([],3) above, we 
    %    would not need this call, but for the sake of clarity…
    KbEventFlush();
    %--- Stimulus presentation loop.
    for fi=1:nStimFrames
      %--- Draw frame 'fi' of stimulus animation (here a moving and expanding black square).
      if fi<nStimFrames
        Screen('FillRect', wnd, 0, fi*[2,2,10,10]);
      end
      %--- Make new frame visible.
      if fi==1
        stimStartTi(1) = Screen('Flip', wnd);
      else
        %--- 'stimFrameDuration' refers to an animation frame and should be rounded to an 
        %    integer multiple 'ifi' {inter-frame-interval, basically 1/Screen('FrameRate', wnd)}. 
        %    "-ifi/2" makes timing errors less likely.
        stimStartTi(fi) = Screen('Flip', wnd, stimStartTi(fi-1)+stimFrameDuration-ifi/2);
      end
    end
    %--- Wait until a key is pressed, with a timeout of 5 seconds. Do not
    %    use KbQueueWait() for this, because it does not give access to the lists
    %    of timestamps but still resets the queue so that the lists cannot be 
    %    retrieved anymore by calling KbQueueCheck() afterwards.
    timeout = GetSecs()+5;
    while GetSecs()<timeout
      [~,pressedTiList] = KbQueueCheck();
      if any(pressedTiList)
        break
      end
      %--- Yield CPU time. This pause can be long, but should be short enough to 
      %    not make the application appear to be sluggish in accepting user input.
      WaitSecs('YieldSecs', 0.040);      
    end
    %--- The timestamps in the lists returned by KbQueueCheck() can also be abused as key 
    %    states (specifically for the list with "pressed" timestamps it is: ~0:pressed, 0:released).
    if pressedTiList(escapeKeyIdx)
      error('Escape key pressed.');
    end  
    responseIdx = find( pressedTiList(responseKeyIdx) );
    if length(responseIdx)==1
      %--- Here, RT is defined as the response time relative to stimulus animation onset.
      RT = pressedTiList(responseKeyIdx(responseIdx)) - stimStartTi(1);
    else 
      RT = 0;
    end
    if RT<0.1 
      %--- Premature or no or multiple response => invalid response
      fprintf('Invalid response.\n');
    else
      %--- Valid response as far as the timing and the key is concerned.
      fprintf('Valid response (response=%u, RT=%u ms).\n', responseIdx, round(RT*1000));
    end
  end % next trial
  Screen('CloseAll');
  %--- Shut down event queue processing so that the event buffer cannot overflow.
  KbQueueRelease();
  %--- Before ending the script, make sure that all keys are released, so
  %    no key presses "fall through" to the MATLAB's command window 
  %    or editor and mess things up there.
  KbReleaseWait();
catch
  %--- An error occurred: Emergency cleanup.
  Screen('CloseAll');
  KbQueueRelease();
  KbReleaseWait();
  psychrethrow(psychlasterror);
end```

## KbEvent functions
[`KbEventGet()`](http://docs.psychtoolbox.org/KbEventGet), [`KbEventAvail()`](http://docs.psychtoolbox.org/KbEventAvail), [`KbEventFlush()`](http://docs.psychtoolbox.org/KbEventFlush): Like the *KbQueue* functions, *KbEvent* functions are also event-based but they do not forget events, even if the same key is pressed several times before the script can check for keyboard input. Moreover, keyboard events can be processed one by one without having the event buffer automatically reset. In one way, *KbEvent* functions seem to offer just a different way of accessing keyboard events which are otherwise maintained by the *KbQueue* functions. But under the hood, each group of functions actually works with its own copy of keyboard events, which makes them work rather independently from one another. This is reason enough for making the clear distinction between the two, at least in this overview. Regarding the naming, "queue" vs. "event" (vs. "buffer"), see the side note in the *KbQueue* section above.<br/>
As far as the *KbEvent* functions are concerned, events are buffered in the sequence they arrive, and `KbEventGet()` removes just the oldest event from the buffer (*pressed* or *released*) without touching possibly newer events. This keyboard event buffer is automatically initialized, started, and stopped along with the keyboard queue, that is, using respective *KbQueue* functions. Otherwise, the keyboard *event buffer* and the keyboard *event queue* live rather separate lives, and the according functions can be mingled in the same script with virtually no side-effects. Not surprisingly, the timestamps returned by `KbEventGet()` are as accurate as those returned by `KbQueueCheck()`.<br/>
*KbEvent* functions are most useful when events appear in very rapid succession and possibly for the same key. Having the event queue and the event buffer being implemented rather independently from one another allows using both for different things. For example, *KbQueue* can be used for handling normal keyboard responses, while *KbEvent* is used for registering MRI triggers, which are often fed into the system via virtual key presses. Obviously, there will be still the problem of ignoring trigger events in the *event queue* and ignoring real keyboard input in the *event buffer*, but this might be still easier to cope with than having to handle both event types by only one interface, either *KbQueue* or *KbEvent*.

### Example (KbQueue+KbEvent functions)
(for more example code, see [PsychDemos/KbQueueDemo.m](https://github.com/Psychtoolbox-3/Psychtoolbox-3/blob/master/Psychtoolbox/PsychDemos/KbQueueDemo.m))

For one part, this is basically the *KbQueue* example: 5 trials are presented, where the stimulus is a black square which moves from the upper left corner while becoming bigger. The response may already be given while the stimulus is still moving, but has to be given 5s latest after the stimulus disappeared. The script is sensitive to only the cursor keys as far as valid response keys are concerned.<br/>
In addition, it is assumed that an external device sends triggers in form of virtual key presses of the 't' key. The start of the first trial is deferred until the first trigger has been received. Thereafter, every other trial is only started once three more triggers have been received. So when running the example, you have to hit the 't' key for simulating the trigger input and the cursor keys for the subject's responses. Trigger times are logged (see according messages in the command window once the example code has finished). The script can be aborted with the Escape key.

```matlab
try
  wnd = Screen('OpenWindow',0);
  ifi = 1/Screen('FrameRate',wnd);
  stimFrameDuration = 5*ifi;
  nStimFrames = 30;
  %--- 'responseKeyIdx' is a vector of 4 "keycode" list indices which correspond to the respective keys.
  responseKeyIdx = KbName({'left','right','up','down'});
  escapeKeyIdx = KbName('esc');
  triggerKey = KbName('t');
  %--- Get the KbQueue up and running.
  KbQueueCreate();
  KbQueueStart();
  %--- Trial loop.
  triggerTi = [];
  for trial=1:5
    %--- KbReleaseWait() will also block if the trigger key is 'pressed', 
    %    which is assumed to be short enough for being ignored here.
    KbReleaseWait();
    %--- Inter-trial-pause.
    pause(1);
    %--- Collect trigger input and sync the trial start of every other trial 
    %    to every 3rd trigger, beginning with the first trial.
    while KbEventAvail() || (mod(trial,2)==1 && length(triggerTi)<1+(trial-1)/2*3)
      ev = KbEventGet([],9999);
      if ev.Pressed
        switch ev.Keycode
          case escapeKeyIdx
            error('Escape key pressed.');
          case triggerKey
            triggerTi(end+1) = ev.Time;
        end
      end
    end
    %--- Instead of calling KbQueueFlush(), we could also call KbQueueCheck(), 
    %    because KbQueueCheck() also resets the queue, like KbQueueFlush() does.
    KbQueueFlush();
    %--- Stimulus presentation loop.
    for fi=1:nStimFrames
      %--- Draw frame 'fi' of stimulus animation (here a moving and expanding black square).
      if fi<nStimFrames
        Screen('FillRect', wnd, 0, fi*[2,2,10,10]);
      end
      %--- Make new frame visible.
      if fi==1
        stimStartTi(1) = Screen('Flip', wnd);
      else
        %--- 'stimFrameDuration' refers to an animation frame and should be rounded to
        %    an integer multiple 'ifi' {inter-frame-interval, basically 1/Screen('FrameRate', wnd)}. 
        %    "-ifi/2" makes timing errors less likely.
        stimStartTi(fi) = Screen('Flip', wnd, stimStartTi(fi-1)+stimFrameDuration-ifi/2);
      end
    end
    %--- Wait until a key is pressed, with a timeout of 5 seconds. Do not
    %    use KbQueueWait() for this, because it does not give access to the lists
    %    of timestamps but still resets the queue so that the lists cannot be 
    %    retrieved anymore by calling KbQueueCheck() afterwards.
    timeout = GetSecs()+5;
    while GetSecs()<timeout
      [~,pressedTiList] = KbQueueCheck();
      %--- The timestamps in the lists returned by KbQueueCheck() can also be abused as key 
      %    states (specifically for the list with "pressed" timestamps it is: ~0:pressed, 0:released).
      if pressedTiList(escapeKeyIdx)
        error('Escape key pressed.');
      end  
      %--- We are only looking for reponse key presses, thereby ignoring trigger key events. 
      responseIdx = find( pressedTiList(responseKeyIdx) );
      if ~isempty(responseIdx)
        break
      end
      %--- Yield CPU time. This pause can be long, but should be short enough to 
      %    not make the application appear to be sluggish in accepting user input.
      WaitSecs('YieldSecs', 0.040);      
    end
    if length(responseIdx)==1
      %--- Here, RT is defined as the response time relative to the onset of the stimulus animation.
      RT = pressedTiList(responseKeyIdx(responseIdx)) - stimStartTi(1);
    else 
      RT = 0;
    end
    if RT<0.1 
      %--- Premature or no or multiple response => invalid response
      fprintf('Invalid response.\n');
    else
      %--- Valid response as far as the timing and the key is concerned.
      fprintf('Valid response (response=%u, RT=%u ms).\n', responseIdx, round(RT*1000));
    end
  end % next trial
  %--- Get the last bunch of triggers
  while KbEventAvail()
    ev = KbEventGet();
    if ev.Keycode==triggerKey
      triggerTi(end+1) = ev.Time;
    end
  end
  Screen('CloseAll');
  fprintf('Trigger(%u) = %.3f s\n', [1:length(triggerTi);triggerTi-triggerTi(1)]);
  %--- Shut down event queue processing so that the event buffer cannot overflow.
  KbQueueRelease();
  %--- Before ending the script, make sure that all keys are released, so
  %    no key presses "fall through" to the MATLAB's command window 
  %    or editor and mess things up there.
  KbReleaseWait();
catch
  %--- An error occurred: Emergency cleanup.
  Screen('CloseAll');
  KbQueueRelease();
  KbReleaseWait();
  psychrethrow(psychlasterror);
end
```

## GetChar functions
`GetChar()`, `GetCharTest()`, `CharAvail()`, `FlushEvents()`: Using these functions is actually not recommended, at least not for any remotely timing-relevant stuff. These functions do not rely on PTB's *PsychHID* module but on the key event processing of the operating system and MATLAB, which makes their behavior rather dependent on the particular execution environment, especially when it comes to timing accuracy and interoperability with other keyboard functions.<br/>
*GetChar* functions do not require additional setup functions (expect maybe `ListenChar()`) and they return characters (letters, digits) instead of abstract key codes or maps of key states. The shift key, for example, is not returned directly but determines whether a returned letter would be upper or lower case. Moreover, *GetChar* functions are essentially event-based, so key events are safely registered, irrespective of potentially inaccurate timing and other quirks.

# Mouse and keyboard devices
The mouse button states can be checked using [`GetMouse()`](http://docs.psychtoolbox.org/GetMouse) which is similar to [`KbCheck()`](http://docs.psychtoolbox.org/KbCheck). But also `KbCheck()` and all the other *KbXXX* functions can be used for the mouse buttons, if the first parameter passed to these functions is a mouse device index. The index can be found using [`GetMouseIndices()`](http://docs.psychtoolbox.org/GetMouseIndices). For a mouse device, only the first entries of the "keycode" maps returned by some *KbXXX* functions are relevant, and these entries refer to the left, right and middle mouse button respectively.<br/>
Using the *deviceIndex* of the *KbXXX* can also be useful for receiving input only from one device of the same type (i.e., mouse or keyboard), if there is more than one connected. This is not supported on all operating systems though. See also [`GetKeyboardIndices()`](http://docs.psychtoolbox.org/GetKeyboardIndices) and [`GetGamepadIndices()`](http://docs.psychtoolbox.org/GetGamepadIndices).

# Timing aspects
Here are a few aspects to keep in mind when looking at the timing of input processing.
1. **Sources of timing inaccuracy**<br/>
Psychtoolbox can do only so much when it comes to timing accuracy, because there are potential troublemakers further upstream, namely the operating system, the transmission line (USB bus), and the keyboard device with its µ-controller. The timing behavior might vary with system load, the number and type of devices connected to the USB bus, and the keyboard or mouse model.

1. **Average latency and latency variance**<br/>
Although the time difference, or latency, between the physical event (electrical contact of a key switch being closed or opened) and the time by which a timestamp is assigned or by which the script becomes aware of the input event, might be quite long on average, this is not necessarily true for the variance, which might be considerably smaller. Fortunately, it is often the variance which is more important in an experiment, because reaction times are usually compared across two or more conditions, in which case any common average latency cancels out, no matter how long it might be.<br/>
For example, a button event of a standard USB mouse under Windows has an average latency of around 25ms (25ms from the electrical contact being closed until the application becoming aware of it), whereas the standard deviation is just 2.6ms.

1. **Timestamps and time of reception**<br/>
If timestamps are provided by the system, these timestamps are obviously more accurate and come with less latency than timestamps assigned at the very time the application becomes aware of the input events. This is why timestamps are used in the first place. However, getting more accurate timestamps might come at the price of slightly higher latencies. For interactive applications, however, short latencies might be more important than accurate timestamps, which then speaks for using the most direct keyboard function available, which would be `KbCheck()`. But, as usual, it all depends ...

1. **Reaction times**<br/>
Usually, it is not the absolute response time which is of interest but the time difference between the response and some other event like, for example, the stimulus onset. So in order to get most accurate reaction times, both times have to be measured as accurate as possible, the time of the reference event (e.g., stimulus onset) and the time of the response event (key press). So whenever possible, use the timestamps provided by the respective functions (e.g., the `Screen('Flip',...)` and *KbXXX* functions) rather than`GetSecs()`.

