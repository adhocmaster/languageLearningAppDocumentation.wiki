# Namespace
languageApp.modules.test.usercontrols

# Overview
This control adds a exercise ListView to the page. One single list can contain any type of exercise. All it needs is a list of exercises. It has two _SetData_ method. Parameters are listed below-

* A List of ExerciseModel
* A data context (_dynamic_) [Can be a viewmodel] and A ObservableCollection of ExerciseModel

_ExerciseModel_ class is created as a wrapper to present any type of exercise. It is a plain old C# object. ExerciseModel has two dynamic members _exercise_ and _exerciseControl_. The reader should be inclined to get only the exercises sometimes. The _exercise_ object will contain the content.

_**Note**: Each of the **SetData** method has a boolean flag defaulted to "true". This ensures the exercises are loaded in an expanded view. To get a collapsed view, simply setting the flag to "false" will do the trick._

# How To

### Setting up
Get an instance of the user control, either by defining in xaml or by creating it in code. For testing purpose, I will assume it is named _ExerciseListView_. Suppose, I have a _List<ExerciseModel>_ ready at hand, named exerciseList. Now calling `ExerciseListView.SetData( exerciseList );` will suffice. Alternatively, to get a collapsed view `ExerciseListView.SetData( exerciseList, false );`

### Modifying
If not satisfied with the current view, it can be tweaked a bit. 

In order to enable exercise selection, the method _SetInteractableContrl_ will add check boxes to the exercises.
  ExerciseListView.SetInteractableControl();

The difficulty level can be hidden using _HideDifficultyLevel_ method.
  ExerciseListView.HideDifficultyLevel();

### Events
After setting up the control, we now move on to the events that it fires. It has three events that the user can subscribe to.

* __ExerciseListControlLoadedEvent__ : This event has default _EventHandler_ delegate prototype. `void <function_name> (object, EventArgs)`. It is fired when the user control loads. The user may be interested in setting up when the event fires.

* __ExerciseSelectedEvent__ : This event has delegate prototype `void <function_name> (object, ExerciseModel)`. It is fired when a new exercise has been selected and sends the newly selected _ExerciseModel_.

* __ExerciseUnselectedEvent__ : This event has delegate prototype `void <function_name> (object, ExerciseModel)`. It is fired when a new exercise has been deselected and sends the newly discarded _ExerciseModel_. 

# Sample Code
        internal override void InitBindings ()
        {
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

# Important Facts
When using _SetData_ with only _List<ExerciseModel>_, be weary, hence, it will not update automatically if the List instance updates, you have to pass a new instance every time, as I have done in sample code. However, if _SetData_ with _ObservableCollection_ is used, the list will automatically update with the collection changed on either end.