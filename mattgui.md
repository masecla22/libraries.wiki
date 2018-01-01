mattgui.h is a library designed for somewhat of control inside the console using an UI.
To use it include it with `#include "mattgui.h"` or `#include <mattgui.h>`.
Then call the function gui(); with 1 parameter.
The parameter needs to be formatted this way:
"Option 1/ Option 2/Option 3/"

The returned value is an integer starting from 0 that shows which option was chosen.

Snippet:
`#include <iostream>`
`#include <mattgui.h>` 
`using namespace std;`
`int main()`
`{`
`int a = gui("Opt 1/Opt 2/ Opt 3/");`
`if(a==0)`
`{`
`//Option 1`
`}`
`if(a==1)`
`{`
`//Option 2`
`}`
`if(a==2)`
`{`
`//Option 3`
`}`
`return 0;`
`}`
