Picker (select) component for React Native. (Android & iOS)

Demo:

![react native picker demo select](https://user-images.githubusercontent.com/14923844/100311069-ce4d7400-2fe9-11eb-8144-73738ea3fdb1.gif)

[Demo Source Code](https://github.com/caoyongfeng0214/rn-overlay/wiki/Demo:-Picker)

# Props

### some styles
**inputStyle**、**itemStyle**、**itemTextStyle**、**containerStyle**、**headStyle**、**closeTextStyle**、**confirmTextStyle**、**focusBoxBorderColor** 。
![react native picker Style](https://user-images.githubusercontent.com/14923844/100315066-f7263700-2ff2-11eb-9a01-ae317620a415.png)

### placeholder
`String`. display some text when not any item be selected.

### placeholderColor
`String`. font color of placeholder.

### value
`String or Number`. value of the selected item.

### closeText
`String`. text on [ CloseButton ]. default value: 'Close' .

### confirmText
`String`. text on [ ConfirmButton ]. default value: 'Confirm' .

### head
`Component or Function`. custom [ Head ] .

### items
`Array`. The items for the component to render. Each item should be in the following format: `{ label: 'Javascript', value: 0 }` .

### onShow
`Function`. callback triggered right after the shown of the picker.

### onClose
`Function`. callback triggered right after the closed of the picker.

### onConfirm
`Function`. callback triggered right after clicked [ ConfirmButton ].

### onChange
`Function`. call the function after selected item changed.

# Instance Methods

### show()
open the picker.

### close()
close the picker.

### fireConfirm()
fire `confirm` event of the picker. same as click [ ConfirmButton ] .