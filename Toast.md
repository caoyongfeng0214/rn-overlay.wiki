Similar to [https://reactnative.dev/docs/toastandroid](https://reactnative.dev/docs/toastandroid).

show a **Toast** on iOS and Android. 

Demo:

![react-native-overlay Toast demo](https://user-images.githubusercontent.com/14923844/99892158-fae15300-2cac-11eb-9f54-7c0736498e1c.gif)

[Demo Source Code](https://github.com/caoyongfeng0214/rn-overlay/wiki/Demo:-Toast)

---

# Installation

[https://github.com/caoyongfeng0214/rn-overlay#installation](https://github.com/caoyongfeng0214/rn-overlay#installation)

# Usage

```js
import React from 'react';
import { View, Button, Overlay, Easing } from 'react-native';

// Toast class
const Toast = Overlay.Toast;


class App extends React.Component {
    constructor(props) {
        super(props);
    }

    onToastShowClick = () => {
        Toast.show('Hello Toast');
    }


    render() {
        return <View style={{paddingTop: 200}}>
            <Button title="Show a Toast" onPress={this.onToastShowClick}/>
        </View>;
    }
}

export default App;
```

---

# Enums

### Position

values:

* Center (default value)
* Left
* Right
* Top
* Bottom
* LeftTop
* LeftBottom
* RightTop
* RightBottom

---

# Static Methods

### show(msg, [duration, [options]])
show a Toast.

**params**

&emsp;&emsp;***msg:*** `String`. a string with the text to toast.

&emsp;&emsp;***duration:*** `Number`. the duration of the toast. millisecond. default value: `680` .

&emsp;&emsp;***options:*** `object`

&emsp;&emsp;&emsp;&emsp;***textStyle:*** `Object`. style of text. same as [Text Component](https://reactnative.dev/docs/text) .

&emsp;&emsp;&emsp;&emsp;***animateEasing:*** easing of animate. default value: `Easing.elastic(3)`. reference: [https://reactnative.dev/docs/easing](https://reactnative.dev/docs/easing)

&emsp;&emsp;&emsp;&emsp;***easingDuration:*** `Number`. the duration of the animate easing. millisecond. default value: `680` .

&emsp;&emsp;&emsp;&emsp;***position:*** `Toast.Position Enums`. the position of the toast. default value: `Toast.Position.Center`.

&emsp;&emsp;&emsp;&emsp;***onShow:*** `Function`. callback function when the Toast shown.

&emsp;&emsp;&emsp;&emsp;***onClose:*** `Function`. callback function when the Toast closed.

