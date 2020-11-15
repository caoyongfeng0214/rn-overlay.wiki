Demo Source Code

```js
import React from 'react';
// the Overlay is rn-overlay
import { View, Button, Text, Modal, Overlay } from 'react-native';

class App extends React.Component {
    constructor(props) {
        super(props);

        this.state = {
            leftbottom: false,
            rightbottom: false,
            inmodal: false,
            modal: false
        };
    }

    onOverlayShowClick = () => {
        // Overlay.show() will create a instance of Overlay and show it
        let overlay = Overlay.show({
            // style of the Overlay
            style: {
                justifyContent: 'center'
            },
            // content of the Overlay
            children: <View style={{paddingVertical:80, backgroundColor:"white"}}>
                <Button title="Close the Overlay" onPress={() => { overlay.close(); }}/>
            </View>,
            // callback function when the Overlay shown
            onShow: () => {
                console.log('Overlay shown');
            },
            // callback function when the Overlay closed
            onClose: function() {
                console.log('Overlay closed');
            }
        });
    }

    onLeftBottomClick = () => {
        this.setState({
            leftbottom: true
        });
    }

    onShowInModalClick = () => {
        this.setState({inmodal: true});
    }

    render() {
        return <View style={{paddingTop: 200}}>
            <Button title="Show a Overlay" onPress={this.onOverlayShowClick}/>
            <Button title="Left Bottom" onPress={this.onLeftBottomClick}/>
            <Button title="Right Bottom" onPress={() => this.setState({rightbottom: true})}/>
            <Button title="Show in Modal" onPress={() => this.setState({modal: true})}/>
            <Overlay visible={this.state.leftbottom} style={{left:0, bottom:0, width:160, backgroundColor:"#aaa"}}>
                <View style={{paddingVertical:100}}>
                    <Button title="Close" onPress={() => this.setState({leftbottom: false})}/>
                </View>
            </Overlay>
            <Overlay visible={this.state.rightbottom} style={{right:0, bottom:0, width:160, backgroundColor:"yellow"}}>
                <View style={{paddingVertical:100}}>
                    <Button title="Close" onPress={() => this.setState({rightbottom: false})}/>
                </View>
            </Overlay>
            <Modal visible={this.state.modal} transparent={true}>
                <View style={{paddingVertical:100, backgroundColor:"#bbb"}}>
                    <Text style={{textAlign:"center"}}>This is a Modal</Text>
                    <Button title="Show a Overlay" onPress={this.onShowInModalClick}/>
                    <Button title="Close Modal" onPress={() => this.setState({modal: false})}/>
                    <Overlay visible={this.state.inmodal} style={{width:"50%", backgroundColor:"yellow", justifyContent:"center"}}>
                        <Button title="Close" onPress={() => this.setState({inmodal: false})}/>
                    </Overlay>
                </View>
            </Modal>
        </View>;
    }
}

export default App;
```