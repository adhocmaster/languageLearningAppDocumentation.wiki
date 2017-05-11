#### First of all include LanguageAppBackEndWrapper.dll into C# project reference.
###### while using backend functionalities use namespace for this dll and create an object 
    BackEndWrapper backEndWrapper = new BackEndWrapper();

### To start a call
    backEndWrapper.StartVoiceCall("callid");  // here callid is the identifier of a call session
### To add any participant in a call
    backEndWrapper.AddParticipant("callid", ip, port);
### To record this call
    backEndWrapper.StartVoiceCallRecord("callid");
### To pause this call record
    backEndWrapper.PauseVoiceCallRecord("callid");
### To resume paused call record
    backEndWrapper.ResumeVoiceCallRecord("callid");
### To stop recording
    backEndWrapper.StopVoiceCallRecord("callid");
### To add another participant in that call
    backEndWrapper.AddParticipant("callid", ip, port);
### To remove any participant
    backEndWrapper.RemoveParticipant("callid", ip, port);
### To end the call
    backEndWrapper.StopCall("callid");

### while closing scope/life cycle of backEndWrapper object, use
    backEndWrapper.ReleaseResources();
