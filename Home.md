下面是米屋中的一个设备定义

``` kotlin
package miwu.device

import miwu.support.base.MiwuDevice
import miwu.annotation.*
import miwu.widget.*

@Device("example")
@Widgets(
    Text::class
)
class Example : MiwuDevice()
```