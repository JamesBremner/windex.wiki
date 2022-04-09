Complete sample code for a hello world application

```C++
// include the header only windex gui framework
#include "wex.h"

int main()
{
    // construct top level application window
    wex::gui& form = wex::maker::make();
    form.move({ 50,50,400,400});
    form.text("Hello world from windex");

    form.events().draw([&]( PAINTSTRUCT& ps )
    {
            wex::shapes S( ps );
            S.text( "hello world", {50,50,50,25} );
    });

    // show the application
    form.show();

    //Pass the control of the application to the windows message queue.
    form.run();

    return 0;
}
```