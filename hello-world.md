Complete sample code for a hello world application

```C++
// include the header only windex gui framework
#include "wex.h"

int main()
{
    using namespace wex;

    // construct top level application window
    wex::gui& form = wex::topWindow();
    form.move({ 50,50,400,400});
    form.text("Hello world from windex");

    form.events().draw([&]( PAINTSTRUCT& ps )
    {
            DrawText(
                ps.hdc,
                "hello world",
                -1,
                &ps.rcPaint,
                DT_NOCLIP);
    });

    // show the application
    form.show();

    //Pass the control of the application to the windows message queue.
    wex::run()

    return 0;
}
```