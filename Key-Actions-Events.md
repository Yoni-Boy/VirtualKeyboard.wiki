The all key actions declare on 'interfaces\key-actions.ts'
 

## **1. validate:**
    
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

**## 2. accept:** 

    accept: ((args: string) => boolean | void) | undefined;
    **args **is the input text value.     

 