# Overview
ExerciseDashboardControl is a UserControl, designed to give the user a control over various types of exercises available in the database. This will give you access to

* List of various types of exercises ( indicated by the combobox )
* Search by tag (_currently only one tag_)
* Pagination implemented for both tag search and normal view
* Basic Exercise type of the selected item

This control uses a ListView designed to host any type of exercises available. Currently, the list only shows only one type of exercise in a list. However, the design is expected to host mixture of any types of exercise available. Technically, the user control consists of a DockPanel containing buttons and a ListView bound to type of _ExerciseModel_ class (located in _modules.core_)

# How to
In order to use the UserControl, there are two ways to achieve this. You can either attach it in a dynamic approach via code, bind it in an xaml or directly use it in xaml. However, I will assume, we already have an instance of the control. In order for the ExerciseDashboardControl to function properly, we need to attach a ExerciseDashboardViewModel to it. We need only just 4 lines of code, at most. Suppose the instance of ExerciseDashboardControl is named _exerciseDashboardControl_ and same of ExerciseDashboardViewModel be _exerciseDashboardViewModel_.  

    exerciseDashboardControl.DataContext = exerciseDashboardViewModel;
    exerciseDashboardControl.ExerciseList.ItemsSource = exerciseDashboardViewModel.exercises;
    exerciseDashboardControl.SearchByTag.TextChanged += exerciseDashboardViewModel.OnTagSearchTextChanged;

Here, at first, we set the data context, followed by setting the item source for the exercise list (this sometimes does not get bound automatically, so for now, to be safe ) and finally, a TextChanged event listener. These are the bare minimum. 

If you want to use it as a dialog of some sort, with buttons. Then you need to set the visibility of the buttons by using the method `void buttonTrayVisibility( bool visibility )`. Now, if we need access to the selected item, we need only just register a listener of type  

    void <function_name> ( object sender, BasicExercise args )


We need to register this to _DialogResultEvent_ event. Thus, the code will be  

    exerciseDashboardControl.buttonTrayVisibility(true);
    exerciseDashboardControl.DialogResultEvent += <function_name>;