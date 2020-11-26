Picker component for React Native. (Android & iOS)

![react native picker demo select](https://user-images.githubusercontent.com/14923844/100311069-ce4d7400-2fe9-11eb-8144-73738ea3fdb1.gif)

```js
import React from 'react';
import { View, Button, Text, Overlay } from 'react-native';

const Picker = Overlay.Picker;

class App extends React.Component {
    constructor(props) {
        super(props);

        this.state = {
            v0: -1,
            v1: 5
        };
    }

    render() {
        let items = [
            { label: 'NodeJs', value: 0 },
            { label: 'C#', value: 1 },
            { label: 'Python', value: 2 },
            { label: 'Lua', value: 3 },
            { label: 'C++', value: 4 },
            { label: 'Erlang', value: 5 },
            { label: 'Java', value: 6 },
            { label: 'Visual Basic', value: 7 },
            { label: 'Object-C', value: 8 },
            { label: 'Perl', value: 9 },
            { label: 'Go', value: 10 }
        ];

        return <View style={{paddingTop:88}}>
            <Text style={{fontSize:30, textAlign:'center', paddingBottom:20}}>Picker (select)</Text>
            <Picker value={this.state.v0}
                placeholder="Select an Item"
                placeholderColor="#999"
                items={items}
                // call the function after clicked [Confirm] button
                onConfirm={(selectedVal, selectedIdx, selectedItem) => {
                    this.setState({
                        v0: selectedVal
                    });
                }}
            />

            <View style={{paddingTop:28, paddingBottom:10}}><Text style={{textAlign:'center'}}>Custom Head</Text></View>
            <Picker value={this.state.v1}
                items={items}
                head={function() { // custom head
                    return <View style={{backgroundColor:'yellow', flexDirection:'row', justifyContent:'center', alignItems:'center', paddingVertical:18}}>
                        <Text>CustomHead</Text>
                        <Button title="确定" onPress={() => {
                            // fire confirm event ==> select and close
                            this.fireConfirm();
                        }}/>
                        <Button title="关闭" onPress={() => {
                            this.close();
                        }}/>
                    </View>;
                }}
                // call the function after clicked [Confirm] button
                onConfirm={(selectedVal, selectedIdx, selectedItem) => {
                    this.setState({
                        v1: selectedVal
                    });
                }}
            />
        </View>;
    }
}

export default App;
```