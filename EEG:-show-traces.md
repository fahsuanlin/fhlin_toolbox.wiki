# EEG: show traces

Here we show how to display multiple EEG traces in a GUI in Matlab. The data were from a steady-state visual evoked potential experiment. Data were collected from a system (BrainAmp MR Plus, Brain Products, Gilching, Germany) with a thirty-two channel electrodes EEG cap (EASYCAP, Herrsching, Germany). 

All data can be [downloaded here.](https://drive.google.com/open?id=1JL7yYrHjaRPkEJ8-5oDHJffXvbSh7Pje)

We have some very rough preprocessing on the data, including 1) re-referencing (subtracting the average time series across all electrodes from the time series at each electrode), 2) high-pass filtering (cut-off at 0.1 Hz), and 3) trimming off the first 20 seconds off.

By running the script shown at the end of this page, you will have a window displaying EEG traces from all electrodes.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_all_traces.png]]

## Browse traces

You can use four buttons at the lower left corner of the figure ("<<", "<", ">", ">>") to move the window of all traces forward (">") or backward ("<"). The double-arrows are for fast-forwarding and fast-rewinding. "<" and ">" will temporally shift 1/5 of the traces in the window, while "<<" and ">>" will temporally shift one window span of all traces by a single button clicking.

You can also move the horizontal scroll bar to move the traces.

As you shift the traces across time, the corresponding timing indices, including the beginning and the ending indices (in samples; 1-based) and timing (in seconds) will be updated. These timing indices are shown in the edit boxes at the right-lower end of the trace window. As these are edit boxes, you can also manually set these timing indices. Traces will be moved accordingly.

## Window span

The span of the trace window is set to 2 s by default. You may use the list box at the bottom at the center to select your window span, which can be 0.1 s, 0.5 s, 1 s, 2 s, 5 s, 10 s, or 30 s.

## Triggers

Triggers indicating the onset of the visual stimuli were recorded in the data. They were numerically encoded by "1" and "10". To visualize EEG around these triggers, you can select the corresponding trigger in the list box at the right lower part of the window. For example, if you choose trigger "1", the trace will move to the first occurrence of this trigger by plotting a vertical green line. There are also two edit boxes showing the timing of the trigger (in samples and in seconds). 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_all_traces_trigger10.png]]

For all other triggers (than the selected one), they will be marked by vertical gray dashed lines, if they are inside the span of the display.

### next/previous trigger
To move to the next (or previous) trigger (of the same number), you can click the button ">" (or "<") at the right (or left) side of the trigger list box. The window will move all traces to the next (or previous) trigger.

## Example script

Here is an example script to do the pre-preocssing, analyze triggers, and show EEG traces.

```

close all; clear all;

headerFile = {
    '../eeg_raw/SSVEP_out_1.vhdr';
    };

markerFile={
    '../eeg_raw/SSVEP_out_1.vmrk';
    };

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% EEG setup
%
n_chan=32; %64-channel EEG;
select_channel={ 'Fp1'    'Fp2'    'F3'    'F4'    'C3'    'C4'    'P3'    'P4'    'O1'    'O2'    'F7'    'F8'    'T7'    'T8'    'P7'    'P8'    'Fz'    'Cz'    'Pz'    'Oz'    'FC1'    'FC2'    'CP1'    'CP2'    'FC5'    'FC6'    'CP5'    'CP6'    'TP9'    'TP10'    'POz'    'ECG'};
eeg_channel=[1:31];
ecg_channel=[32];


flag_reref= [1]; %referencing: remove the average time course across all electrodes from the time course at each individual electrode
flag_hp=    [1]; %high pass filtering at 0.1 Hz

time_trim=[20];     %trim off the first few seconds...

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% start processing
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

for f_idx=1:length(headerFile)
    [dummy,fstem]=fileparts(headerFile{f_idx});
    fprintf('reading [%s]...\n',fstem);
    
    % first get the continuous data as a matlab array
    eeg{f_idx} = double(bva_loadeeg(headerFile{f_idx}));
    
    % meta information such as samplingRate (fs), labels, etc
    [fs(f_idx) label meta] = bva_readheader(headerFile{f_idx});
    
    found_channel={};
    for s_idx=1:length(select_channel)
        IndexC = strcmp(lower(label),lower(select_channel{s_idx})); %change all labels into lower case
        Index = find(IndexC);
        
        if(~isempty(Index))
            fprintf('\tChannel [%s] found:: index=%03d \r',select_channel{s_idx},Index);
            if(strcmp(lower(select_channel{s_idx}),'ecg'))
                ecg_channel=Index;
            else
                eeg_channel(s_idx)=Index;
            end;
            found_channel{end+1}=select_channel{s_idx};
        else
            fprintf('\tChannel [%s] not found! \r',select_channel{s_idx});
        end;
    end;
    fprintf('\n');
    
    ecg{f_idx}=eeg{f_idx}(ecg_channel,:)';
    eeg{f_idx}=eeg{f_idx}(eeg_channel,:);
    
    %re-referencing
    if(flag_reref(f_idx))
        fprintf('\treferencing...\n');
        eeg_ref{f_idx}=mean(eeg{f_idx},1);
        for ch_idx=1:size(eeg{f_idx},1)
            eeg{f_idx}(ch_idx,:)=eeg{f_idx}(ch_idx,:)-eeg_ref{f_idx};
        end;
    else
        eeg_ref{f_idx}=[];
    end;
    
    %high-pass filtering
    if(flag_hp(f_idx))
        fprintf('\tHP...\n');
        %high-pass filtering (0.1 Hz)
        Wn = 0.1*2/fs(f_idx);
        N = 3; % order of 3 less processing
        [a,b] = butter(N,Wn,'high'); %bandpass filtering
        for ch_idx=1:size(eeg{f_idx},1)
            eeg{f_idx}(ch_idx,:) = filtfilt(a,b,eeg{f_idx}(ch_idx,:));
        end;
        if(~isempty(eeg_ref{f_idx}))
            eeg_ref{f_idx}=filtfilt(a,b,eeg_ref{f_idx}(:))';
        end;
        
        ecg{f_idx}=filtfilt(a,b,ecg{f_idx}(:))';
    end;
    
    
    %read maker file
    fprintf('\treading triggers...\n');
    mk=textread(markerFile{f_idx},'%s','headerlines',12,'delimiter','\n');
    if(~isempty(mk))
        for mk_idx=1:length(mk)
            tmp=strfind(mk{mk_idx},',');
            for tmp_idx=1:length(tmp)+1
                if(tmp_idx==1)
                    bb=1;
                else
                    bb=tmp(tmp_idx-1)+1;
                end;
                if(tmp_idx==length(tmp)+1)
                    ee=length(mk{mk_idx});
                else
                    ee=tmp(tmp_idx)-1;
                end;
                mk_tmp{tmp_idx}=mk{mk_idx}(bb:ee);
            end;
            
            if(strcmp(mk_tmp{2},'R128')) %MRI trigger
                trigger{f_idx}.event(mk_idx)=trigger_token;
                trigger{f_idx}.time(mk_idx)=str2num(mk_tmp{3}); %data index for the trigger
            elseif(~isempty(findstr(mk_tmp{2},'Sync'))) %sync
                trigger{f_idx}.event(mk_idx)=sync_token;
                trigger{f_idx}.time(mk_idx)=str2num(mk_tmp{3}); %data index for the trigger
            else %true events
                trigger{f_idx}.event(mk_idx)=str2num(mk_tmp{2}(2:end)); %trigger
                trigger{f_idx}.time(mk_idx)=str2num(mk_tmp{3}); %data index for the trigger
            end;
        end;
        dummy=sort(trigger{f_idx}.event);
        events=[dummy(find(diff(dummy))),dummy(end)];
        fprintf('\t\ttotal [%d] events found : {%s}\n',length(events),mat2str(events));
    else
        trigger{f_idx}=[];
    end;
        
    %remove first few seconds (if needed....)
    if(~isempty(time_trim))
        time_trim_idx=round(time_trim*fs(f_idx));
        
        fprintf('trimming [%1.1f] s data {(%d) samples}....\n',time_trim, time_trim_idx);
        ecg{f_idx}=ecg{f_idx}(time_trim_idx+1:end);
        eeg{f_idx}=eeg{f_idx}(:,time_trim_idx+1:end);
        trigger{f_idx}.time=trigger{f_idx}.time-time_trim_idx;
        
        %update trigger info
        idx=find(trigger{f_idx}.time<0);
        trigger{f_idx}.time(idx)=[];
        trigger{f_idx}.event(idx)=[];
    end;

    %show EEG traces
    etc_trace(eeg{f_idx},'fs',fs,'trigger',trigger{f_idx});   
end;
```