# Namespace
languageApp.modules.test.usercontrols

# Overview
This is the dashboard for selecting exercises. This gives the user an interface to select exercises or sometimes view also. Viewing is cumbersome and for that purpose, one can be better off with another user control. I will only talk about selecting here. 

The control returns _ExerciseModel_ type object(s). This _ExerciseModel_ contains two members - _exercise_ and _exerciseControl_. _exercise_ contains the details of the exercise. They are both _dynamic_ objects.
# How To

### Setting Up
For using this control, one has to resolve the `languageApp.modules.test.viewmodel.ExerciseDashboardViewModel` first. This viewmodel is the heart of the user control. First, get an instance of the user control either by xaml or by C#. Suppose, the instance is named _ExerciseDashboard_. For setting up we will use the _SetData_ method. This method has prototype of `void SetData( ExerciseDashboardViewModel, Language ); The second parameter can be set to null, if the user intends to use the language selection available in the control.

### Modifying
In order to enable interact-able dashboard (meaning the selection of exercise will be enabled), the user has to call _SetupInteractableDashboard_.

To hide the language selection, call _HideLanguageSelection_.

To remove the button tray visible at the bottom, call _HideButtonTray_.

Alternatively, one can get a dialog formatted view of the control by calling _SetupAsDialog_. _Note: If this is used, none SetupInteractableDashboard and HideLanguageSelection is not needed.

### Events
The control has four events.

* __ExerciseDashboardControlCloseEvent__ : This event has the prototype `void <function_name> (object, List<ExerciseModel>)`. The event is fired when the _Submit_ or _Close_ button is pressed. On _Submit_ the List<ExerciseModel> will not be null. On the other hand, on _Close_ it will be null.

* __ExerciseDashboardControlLoadedEvent__ : This event has default prototype `void <function_name> (object, EventArgs args)`. The event is fired when the control is loaded.

* __ExerciseSelectionEvent__ : This event has the prototype `void <function_name> (object, ExerciseModel)`. The event is fired when a new exercise is selected and sends the newly selected exercise.

* __ExerciseUnselectionEvent__ : This event has the prototype `void <function_name> (object, ExerciseModel)`. The event is fired when an existing exercise is deselected and sends the newly deselected exercise.

### Sample Code
        internal override void InitBindings ()
        {
            ExerciseDashboard.SetData ( exerciseViewModel, new Language ( ) { shortName = "EN" } );
            ExerciseDashboard.SetupInteractableDashboard ( );
            ExerciseDashboard.HideLanguageSelection ( );

            ExerciseDashboard.ExerciseSelectionEvent += ExerciseDashboard_ExerciseSelectionEvent;
            ExerciseDashboard.ExerciseUnselectionEvent += ExerciseDashboard_ExerciseUnselectionEvent;
            ExerciseDashboard.ExerciseDashboardControlCloseEvent += ExerciseDashboard_ExerciseDashboardControlCloseEvent;
        }

        void ExerciseDashboard_ExerciseDashboardControlCloseEvent ( object sender, List<ExerciseModel> e )
        {
            List<ExerciseModel> newList = new List<ExerciseModel> ( e );
            ExerciseListControl.SetData ( newList );
        }

        void ExerciseDashboard_ExerciseUnselectionEvent ( object sender, ExerciseModel e )
        {
            Console.WriteLine ( "Exercise selected : " + e.exercise.id );
        }

        void ExerciseDashboard_ExerciseSelectionEvent ( object sender, ExerciseModel e )
        {
            Console.WriteLine ( "Exercise removed : " + e.exercise.id );
        }
