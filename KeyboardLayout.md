This interface declare the keyboard layout language pattern.
## KeyboardLayout declaration 
* lang: string // ISO-639 name, 
  For example:
![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/590d2684-106b-44a9-9d4c-a155ca396b39)
  
  lang: "en" for English U.S 
* name: string --> the name of the language, For example:
  name: "English U.S"

* default: string[] // the default keyboard keys, For example:

  default: [
    "` 1 2 3 4 5 6 7 8 9 0 - = {bksp}",
    "{tab} q w e r t y u i o p [ ] \\",
    "{lock} a s d f g h j k l ; ' {enter}",
    "{shift} z x c v b n m , . / {shift}",
    "{accept} .com @ {space}"
  ]

* shift: string[] // the keyboard keys when We press on 'Shift' key. 

* alt: string[] // the keyboard keys when We press on 'Alt' key.

* getDefaultDiplay(): { [button: string]: string } //The keyboards contain couple of special keys like: {bksp},{tab},{accept},{shift},{enter}, ...
  The common denominator of these keyboard keys is that they do not have characters displayed on the input text element, these characters are supposed to  
  perform some kind of event, therefore these characters are marked by '{ }', For each kind of keyboard key We need to display them on keyboard, For  
  example for '{accept}' key we can declare him as "Submit", This function contains a list of mapping characters for all special characters.



* getKeyboardLayout is a method that get the ISO-639 language name and return the KeyboardLayout 

1. ### Custom Keyboard layout installations
You can declare your own custom keyboard layout by define lib-VirtualKeyboard attributes parameters 
<lib-VirtualKeyboard [keyboardLayout]=custom_keyboard_layout></lib-VirtualKeyboard>
In the HTML file
![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/4344e47f-83c9-4826-8208-200b1418a9eb)
  
In the .ts file
![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/22827298-2c86-4447-baaf-3b058c19e66f)

2. ### Default keyboard layouts  
You can declare your keyboard layout by [language]="'en'" attribute with supply ISO-639 name
<lib-VirtualKeyboard [language]="'en'"></lib-VirtualKeyboard>

!! right know there is a lot of language keyboards that missing.

3. ### Installation new ISO-639
* Create new language file at 'virtual-keyboard\src\lib\interfaces\keyboards-layout' in the same pattern like our existence 
  language. 
  for example let create 'emoticons' keyboard

![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/84a103cd-6cfe-4a1b-8ee6-78cf85a92172)

* After We create the keyboard layout language file, We need to update the:
  virtual-keyboard\src\lib\interfaces\keyboards-layout\keyboard-layout.ts file by import the new file,

![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/39ce31a7-c3bd-4bb0-b386-585acaad394f)
 
 And update the language mapping list 

![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/d24256e3-2aad-428d-b3e2-e4c313b18fbc)

Used with the new keyboard layout by adding him in the HTML file:

<p>emoticons virtual keyboard</p>
<lib-VirtualKeyboard [language]="'emo'"></lib-VirtualKeyboard>


The preview:
![image](https://github.com/Yoni-Boy/VirtualKeyboard/assets/64401009/e7205426-46a5-47ff-b571-670e6b6a63d6)


  