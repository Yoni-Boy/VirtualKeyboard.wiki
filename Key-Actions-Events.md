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



**The all key actions declare on 'interfaces\key-actions.ts'**
 

1. ## **Validate**
    
    validate: ((args: string) => boolean) | undefined;
    **args **is the input text value.
    this method return boolean to know if the validation process success or fail.

    When We click on 'accept' button on the virtual keyboard, We will update the input text only if the validate return 'true',
    With this method the user can define witch validate do when we click 'accept'.
    For example if We wont to contain in the text filed only number content, We can declare the validation method like this:

`    if (!isNaN(parseFloat(String(value))) && isFinite(Number(value)))`
      `return true;`
    `else`
      `return false;`

2. ## **Accept**

    accept: ((args: string) => boolean | void) | undefined;
    **args **is the input text value.     

 