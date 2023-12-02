This interface implementation by the user in the app page. 
By this implementation the user can declare his own events handler, For example: 
If the user won't to declare his own accept button event when the user click on 'accept':

![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/6473828b-b535-4823-bcfa-316d2efd3474)

We need to declare the accept event  (trigger when we clicked on 'accept') on the HTML file We need to declare the 'acceptCallBack' attribute:
`<lib-VirtualKeyboard [language]="'en'"  [acceptCallBack]="accept"></lib-VirtualKeyboard>`
And in the .ts file We need to declare the method:

**`public accept(value: string){  `**
  **`alert('accept:' + value);`**
**`} `**

The value is the text input value.

In the future we will add multiple of new key events list