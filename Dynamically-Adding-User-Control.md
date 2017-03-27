User control is defined in the _System.Windows.Controls_ (WPF). User control is helpful for defining control over a portion of a window or page. User control can be added directly adding it to XAML. 

In order to add User Control dynamically to a XAML, we - 

* Create a custom user control with its own design view
* Attach the user control to a XAML component via code

### Creating A Custom User Control
We just extend the User Control base class and call _InitializeComponents()_ in the default constructor.

    public class MyControl : User Control
    {  
      public MyControl()  
      {  
        InitializeComponent();  
      }  
    }

This is the base and now we can define methods or variables to our liking.

### Attaching The Control
Now that we have our control set up, we just need an instance of it. Also, we need a component instance from the window or page where we want to attach it. For test purpose, suppose we have a Grid with x:Name="myGrid". We use Grid.Children.Add to attach it.

    MyControl newControl = new MyControl();
    myGrid.Children.Add( newControl );

Now, if we want to replace it, we have to remove this control first. We can do this by using the Grid.Children
* ##Remove## If we have UIElement instance of the control
* ##RemoveAt## If we have the sequential position of the control in it's parent's tree, starting from the first element in the parent
* ##Clear## If we just want to remove all children (or if we have only one child attached)

We assume _myGrid_ only has one control attached and we want to replace it with another instance of _MyControl_.

    MyControl anotherControl = new MyControl();

    if(myGrid.Children.Count != 0)
      myGrid.Children.Clear();

    myGrid.Children.Add( anotherControl ); 

If _myGrid_ already had 4 child components attached to it. Then, we would use RemoveAt(4) to get rid of our control.

    MyControl anotherControl = new MyControl();

    myGrid.Children.RemoveAt( 4 );
    myGrid.Children.Add( anotherControl );
