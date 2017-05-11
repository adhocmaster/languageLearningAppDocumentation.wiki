#### First of all include LanguageAppBackEndWrapper.dll into C# project reference.
###### while using backend functionalities use namespace for this dll and create an object 
    BackEndWrapper backEndWrapper = new BackEndWrapper();
### To start recording
    backEndWrapper.StartSelfRecord();
### To pause this record
    backEndWrapper.PauseSelfRecord();
### To resume paused record
    backEndWrapper.ResumeSelfRecord();
### To stop recording
    backEndWrapper.StopSelfRecord();

### while closing scope/life cycle of backEndWrapper object, use
    backEndWrapper.ReleaseResources();