# Helper methods for a page

You will need to extend the page from **BasePage** class

### GetIdFromButton

Every button can have a **CommandParameter**. We will heavily use it to pass different kinds of ids. Like if you want to put a button to open the edit form, you can bind the id of the entity to CommandParameter and extract it from the button object. Button object is the "sender" parameter of the click event. BasePage has a method called **GetIdFromButton**  to extract an id if the type is of "long" type. 

    // in BasePage.cs
    long GetIdFromButton( object sender )

**Usage**

    // A Page method handling a button event.
    private void btnViewConversation( object sender, RoutedEventArgs e ) {

        long conversationId = GetIdFromButton( sender );
        //....more lines of code
